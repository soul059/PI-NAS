# Building Your Own NAS with Copyparty and Cloudflare Tunnel

This guide provides a step-by-step process to create your own Network Attached Storage (NAS) using the copyparty software and expose it securely to the internet using Cloudflare Tunnel.

## Prerequisites

* A device to act as your NAS (e.g., a Raspberry Pi, an old computer).
* Python > 3.10 installed
* A Cloudflare account.

## Step-by-Step Guide

### 1. Setting up Copyparty

**a. Installation**

You have several options to install copyparty. Choose the one that best suits your needs:

*   **Using pip (recommended for most users):**
    *   First, ensure you have Python installed. Download and install it from the official website: [https://www.python.org/downloads/](https://www.python.org/downloads/)
    *   During installation, make sure to check the box "Add Python to PATH".
    *   Open a command prompt or terminal and run:
        ```bash
        python3 -m pip install --user -U copyparty
        ```

*   **Self-extracting executable (for ease of use):**
    *   Download `copyparty-sfx.py` from the [official repository](https://github.com/9001/copyparty) [here](https://github.com/9001/copyparty/releases/latest/download/copyparty-sfx.py).
    *   Run it with `python3 copyparty-sfx.py`.

*   **Windows Executable:**
    *   Download `copyparty.exe` for a standalone version on Windows.

*   **Other Platforms:**
    *   **Arch Linux:** Available in the AUR.
    *   **NixOS:** Use the `copyparty` package.
    *   **Android (Termux):** `pip install copyparty`
    *   **iOS (a-Shell):** `pip install copyparty`
    *   **Synology/DSM:** See the official documentation for specific instructions.
    *   **Docker:** Use the official Docker image.

**b. Recommended Dependencies (for thumbnails, media indexing, etc.)**

To enable features like thumbnails for images and videos, media indexing, and audio transcoding, you should install the following dependencies:

*   **Alpine:** `apk add py3-pillow ffmpeg`
*   **Debian/Ubuntu:** `apt install --no-install-recommends python3-pil ffmpeg`
*   **Fedora:** `dnf install python3-pillow ffmpeg --allowerasing`
*   **FreeBSD:** `pkg install py39-sqlite3 py39-pillow ffmpeg`
*   **macOS (Homebrew):** `brew install pillow ffmpeg`
*   **Windows:** `python -m pip install --user -U Pillow` (FFmpeg needs to be downloaded and added to your PATH manually).

**c. Basic Usage**

1.  **Create a folder for your NAS:** This will be the root directory for your files.
2.  **Start copyparty:** Open a terminal or command prompt, navigate to the folder you want to share, and run:
    ```bash
    copyparty
    ```
    This will give everyone read/write access to the current folder.

**d. Recommended Options for Security and Features**

For more control, you can use the following options:

*   `-e2dsa`: Enables general file indexing.
*   `-e2ts`: Enables audio metadata indexing (requires FFprobe or Mutagen).
*   `-v /mnt/music:/music:r:rw,foo -a foo:bar`: This is a more advanced example. It:
    *   Shares the `/mnt/music` directory as `/music` on the web interface.
    *   Makes it readable by everyone (`r`).
    *   Gives read-write access (`rw`) to a user named `foo` with the password `bar`.

### 2. Running Copyparty as a Service (Recommended)

For a more robust setup, it is highly recommended to run `copyparty` as a service. This ensures that it starts automatically on boot and runs in the background. This guide focuses on using `systemd`, which is common on many Linux distributions.

**a. Create a Configuration File**

Instead of passing command-line arguments every time, you can use a configuration file. Create a file named `copyparty.conf` in a location of your choice (e.g., `/etc/copyparty.conf`). Here is an example configuration:

official copyparty file [here](https://github.com/9001/copyparty/blob/hovudstraum/docs/example.conf)

```
# /etc/copyparty.conf

# Set the user and group for the process
--chown=your-user:your-group

# Path to your NAS folder
-v /path/to/your/nas/folder:/nas:r:rw,user1

# User accounts
-a user1:password123

# Enable file and audio metadata indexing
-e2dsa
-e2ts

# Important for Cloudflare
--xff-hdr cf-connecting-ip
```

*   Replace `your-user:your-group` with your actual username and group.
*   Modify the `-v` argument to point to your NAS folder and set permissions as needed.
*   Add as many users as you want with the `-a` flag.

**b. Create a `systemd` Service File**

Create a file named `copyparty.service` in `/etc/systemd/system/`:

official copyparty file [here](https://github.com/9001/copyparty/blob/hovudstraum/contrib/systemd/copyparty.service)

```
[Unit]
Description=Copyparty File Server
After=network.target

[Service]
Type=simple
User=your-user
Group=your-group
ExecStart=/usr/local/bin/copyparty -c /etc/copyparty.conf
Restart=always

[Install]
WantedBy=multi-user.target
```

*   Replace `your-user` and `your-group` with your username and group.
*   Make sure the `ExecStart` path to `copyparty` is correct (you can find it with `which copyparty`).

**c. Enable and Start the Service**

1.  **Reload `systemd`:**
    ```bash
    sudo systemctl daemon-reload
    ```
2.  **Enable the service to start on boot:**
    ```bash
    sudo systemctl enable copyparty.service
    ```
3.  **Start the service:**
    ```bash
    sudo systemctl start copyparty.service
    ```
4.  **Check the status:**
    ```bash
    sudo systemctl status copyparty.service
    ```

Now, `copyparty` should be running in the background and will start automatically when your system boots.

**d. Reloading Configuration**

You can reload the accounts and volumes from the configuration files without restarting the `copyparty` service. This is useful for making changes on the fly.

*   **Using `systemd`:**
    ```bash
    sudo systemctl reload copyparty.service
    ```
*   **Using `kill`:**
    ```bash
    kill -s USR1 <pid-of-copyparty>
    ```
*   **From the web interface:** If a user has `a/admin` permission in any volume, they can click the "reload cfg" button in the control panel.

**Note:** Changes to the `[global]` section of the configuration file require a full restart of the service to take effect.

For more information on all available options, you can run `copyparty --help` or check the official documentation.

### 3. Setting up Cloudflare Tunnel with the Web GUI

This section will guide you through creating a Cloudflare Tunnel using the official web GUI, which is a user-friendly way to get started.

**a. Log in to Cloudflare and Add Your Domain**

1.  **Log in:** Go to the [Cloudflare dashboard](https://dash.cloudflare.com) and log in with your account.
2.  **Add a Site:** If you haven't already, click on "Add a Site" and enter the domain name you want to use for your NAS. You will need to own this domain.
3.  **Select a Plan:** Choose a plan (the free plan is sufficient for this purpose) and click "Continue".
4.  **Change Nameservers:** Cloudflare will provide you with new nameservers. You need to go to your domain registrar (where you bought your domain) and update the nameservers to the ones provided by Cloudflare. This process can take some time to propagate.

**b. Access the Zero Trust Dashboard**

1.  From the main Cloudflare dashboard, click on the "Zero Trust" link in the left-hand sidebar.
2.  If it's your first time, you'll be prompted to create a Zero Trust organization. Follow the on-screen instructions to set it up.

**c. Create the Cloudflare Tunnel**

1.  **Navigate to Tunnels:** In the Zero Trust dashboard, go to `Networks > Tunnels`.
2.  **Create a Tunnel:** Click on "Create a Tunnel".
3.  **Choose a Name:** Give your tunnel a descriptive name (e.g., `copyparty-nas`) and click "Save tunnel".
4.  **Install the Connector:** Cloudflare will now provide you with commands to install the `cloudflared` connector on your NAS device. Choose your operating system and copy the provided command. It will look something like this:
    ```bash
    sudo cloudflared service install <YOUR_TUNNEL_TOKEN>
    ```
    Run this command on your NAS device. This will install and run the connector as a service, so it will start automatically.
5.  **Route Traffic to Your Tunnel:** Now you need to tell the tunnel where to send the traffic. This is where you connect your domain to the `copyparty` instance.
    *   **Public Hostname:** Enter the subdomain or domain you want to use (e.g., `nas.your-domain.com`).
    *   **Service:**
        *   **Type:** Select `HTTP`.
        *   **URL:** Enter the local address of your `copyparty` instance (e.g., `localhost:3923`).
6.  **Save the Tunnel:** Click "Save tunnel" to complete the setup.

**d. Important `copyparty` flag for Cloudflare**

When using Cloudflare, run `copyparty` with the `--xff-hdr cf-connecting-ip` flag to ensure that client IP addresses are detected correctly. If you are using the `systemd` service, add this flag to your `copyparty.conf` file.

Your NAS should now be accessible at the public hostname you configured. All traffic will be securely routed through the Cloudflare Tunnel to your local `copyparty` instance.

**e. Creating a Tunnel Without a Domain (Quick Tunnels)**

If you don't have a domain, you can still use Cloudflare Tunnels to get a temporary, random URL.

1.  **Download `cloudflared`:** Get the appropriate version for your OS from the [Cloudflare Zero Trust dashboard](https://one.dash.cloudflare.com/).
2.  **Run the Quick Tunnel command:** Open a terminal or command prompt and run the following command:
    ```bash
    cloudflared tunnel --url http://localhost:3923
    ```
    This will connect to the Cloudflare network and generate a random URL (e.g., `https://random-words-and-letters.trycloudflare.com`). You can use this URL to access your NAS for as long as the command is running.

### 4. Advanced Server Setup

For more permanent or advanced setups, consider the following:

*   **Running as a service:** Use the provided `systemd` or `openrc` service files to run `copyparty` in the background.
*   **Reverse Proxy:** Use `nginx` or another reverse proxy for better HTTPS handling and performance.
*   **Firewall Configuration:** Open the necessary ports on your server's firewall. Here is a comprehensive example:
    ```bash
    firewall-cmd --permanent --add-port={80,443,3921,3923,3945,3990}/tcp
    firewall-cmd --permanent --add-port=12000-12099/tcp
    firewall-cmd --permanent --add-port={69,1900,3969,5353}/udp
    firewall-cmd --reload
    ```

---

*This README is a work in progress. Screenshots for each step will be added soon.*