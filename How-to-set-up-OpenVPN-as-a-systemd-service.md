### How to Automatically Start an OpenVPN Client on Boot (Using `systemd`)

This tutorial shows you how to make your OpenVPN client connect automatically when your Linux system boots. We'll use `systemd`, which is the standard way to manage services on modern Linux distributions.

### Prerequisites

  * A Linux system using `systemd` (Ubuntu, Debian, etc.).
  * An OpenVPN configuration file (e.g., `my_vpn.ovpn`).
  * `sudo` or root access.

-----

### Step 1: Install OpenVPN

First, make sure the `openvpn` package is installed. This also installs the `systemd` service "template" we will use.

```bash
sudo apt update
sudo apt install openvpn
```

-----

### Step 2: Copy and Rename Your Config File

The `systemd` service automatically looks for configuration files in `/etc/openvpn/client/` that end with `.conf`.

Copy your `.ovpn` file to that directory and, most importantly, change its file extension to `.conf`.

```bash
# Replace "my_vpn.ovpn" with your file's name
# Replace "my_vpn" with the name you want the service to have

sudo cp /path/to/your/my_vpn.ovpn /etc/openvpn/client/my_vpn.conf
```

(For example, if your file is `work.ovpn`, you would rename it to `work.conf`).

-----

### Step 3: Handle Authentication (Important\!)

A service that runs on boot cannot ask you for a username or password. You must check how your VPN file handles authentication.

#### Scenario A: Certificate-Only (No Username/Password)

If your `.ovpn` file includes your `<cert>` and `<key>` tags inside it (like the file you showed me) and it **does not** have a line that says `auth-user-pass`, you are done\!

This is the simplest case. You can **skip to Step 4**.

#### Scenario B: Username/Password Required

If your `.ovpn` file *does* have a line that says `auth-user-pass`, you must create a separate file to store your credentials.

1.  **Edit your new `.conf` file:**

    ```bash
    sudo nano /etc/openvpn/client/my_vpn.conf
    ```

    Find the line that says `auth-user-pass` and change it to point to a new file. For example:
    `auth-user-pass /etc/openvpn/client/my_vpn_auth.txt`

2.  **Create the new `auth.txt` file:**

    ```bash
    sudo nano /etc/openvpn/client/my_vpn_auth.txt
    ```

    On the **first line**, put your username.
    On the **second line**, put your password.
    Save and close the file.

3.  **Set Secure Permissions (CRITICAL):**
    You must make this file readable *only* by the root user.

    ```bash
    sudo chmod 600 /etc/openvpn/client/my_vpn_auth.txt
    ```

-----

### Step 4: Enable and Start the Service

Now you can tell `systemd` to manage your VPN. The service name is `openvpn-client@` followed by the name you chose in Step 2 (e.g., `my_vpn`).

1.  **To enable the service** (this makes it start on every boot):

    ```bash
    sudo systemctl enable openvpn-client@my_vpn.service
    ```

2.  **To start the service** (this connects you right now):

    ```bash
    sudo systemctl start openvpn-client@my_vpn.service
    ```

-----

### How to Manage Your VPN Service

You can now manage your VPN like any other system service.

  * **Check the status (and see errors):**

    ```bash
    sudo systemctl status openvpn-client@my_vpn.service
    ```

  * **Stop the VPN:**

    ```bash
    sudo systemctl stop openvpn-client@my_vpn.service
    ```

  * **Restart the VPN (after a config change):**

    ```bash
    sudo systemctl restart openvpn-client@my_vpn.service
    ```

  * **Check if it worked:**
    Run `ip a` and look for a new network interface, usually named `tun0`.

### How to Disable and Remove the Service

To undo everything:

1.  **Stop the service:**

    ```bash
    sudo systemctl stop openvpn-client@my_vpn.service
    ```

2.  **Disable the service (so it doesn't start on boot):**

    ```bash
    sudo systemctl disable openvpn-client@my_vpn.service
    ```

3.  **Remove your config files:**

    ```bash
    sudo rm /etc/openvpn/client/my_vpn.conf
    # Also remove the auth file if you created one:
    # sudo rm /etc/openvpn/client/my_vpn_auth.txt
    ```

4.  **Reload the `systemd` daemon:**

    ```bash
    sudo systemctl daemon-reload
    ```