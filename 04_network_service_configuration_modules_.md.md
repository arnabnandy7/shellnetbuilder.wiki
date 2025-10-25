# Chapter 4: Network Service Configuration Modules

In [Chapter 3: Secure Script Execution Layer](03_secure_script_execution_layer_.md), we learned how `shellnetbuilder` keeps its important instructions safe by encrypting them and only decrypting them temporarily when needed. That's great for security, but what *are* those instructions? What do they actually *do* to your network?

Imagine you're remodeling a kitchen. You might have a contractor who handles security (like locking up expensive tools at night). But you also need skilled plumbers, electricians, and carpenters who know *exactly* how to install a sink, wire an oven, or build cabinets. They follow specific instructions and use the right tools for each job.

In `shellnetbuilder`, these specialized "technicians" or "cookbooks" for each network service are called **Network Service Configuration Modules**. They are the intelligent core that knows how to set up or change services like DHCP, DNS, HTTP, FTP, NFS, and NAT on your RHEL-based operating system.

## What Problem Do These Modules Solve?

Setting up network services manually can be a complex and error-prone process. It involves:
*   Typing many precise commands into the terminal.
*   Editing obscure configuration files (like `/etc/dhcp/dhcpd.conf` or `/etc/exports`).
*   Configuring firewall rules to allow traffic.
*   Starting and enabling services to run automatically.

Each service has its own set of rules and files. Remembering all of this, especially for different Linux distributions, is tough!

**Network Service Configuration Modules** solve this by automating these intricate tasks. They are pre-written, specialized shell scripts that encapsulate all the necessary steps for a particular service. This makes network setup:
1.  **Easier:** You don't need to remember complex commands.
2.  **Faster:** The scripts execute all steps quickly.
3.  **More Reliable:** They follow a tested sequence, reducing human error.

Let's use a concrete example:
**Use Case: Setting up an NFS Server**
1.  You want to share files from your computer (server) with other computers (clients) on the network using NFS.
2.  In `shellnetbuilder`, you navigate to the "NFS Server Setup" [Graphical User Interface (GUI) Frame](02_graphical_user_interface__gui__frames_.md).
3.  You input details like the folder you want to share, the IP address range of clients that can access it, and their permissions.
4.  When you click "Save", the GUI launches the `nfs-server.sh` script (our **Network Service Configuration Module**).
5.  This script then automatically:
    *   Checks if you have root privileges.
    *   Creates the shared directory if it doesn't exist.
    *   Adds an entry to `/etc/exports` (the NFS server's configuration file).
    *   Configures firewall rules to allow NFS traffic.
    *   Restarts the NFS services.
    *   Enables NFS services to start on boot.
6.  The script then reports its success or failure back to the GUI.

This way, a single click triggers a cascade of expert-level commands, saving you time and hassle.

## The Specialized Technicians: How it Works

These modules are essentially smart shell scripts. Here's what they typically do:

| Component Aspect | What it Does                                          | Example Commands/Files                                |
| :--------------- | :---------------------------------------------------- | :---------------------------------------------------- |
| **Input Handling** | Takes configuration details from the GUI as arguments. | `$1`, `$2`, `$3` in the script                        |
| **Root Check**   | Ensures only `root` user can make changes.            | `whoami` command                                      |
| **File Modification** | Edits critical system configuration files.            | `/etc/exports`, `/etc/dhcp/dhcpd.conf`, `/etc/named.conf` |
| **Directory/File Mgmt.** | Creates necessary directories or copies files.        | `mkdir`, `cp`, `chmod`                                |
| **Firewall Setup** | Opens specific ports or configures NAT using `iptables`.| `iptables -A INPUT -p tcp --dport 2049 -j ACCEPT`   |
| **Service Control** | Starts, stops, or restarts network services.          | `service nfs restart`, `service dhcpd start`          |
| **Enable on Boot** | Configures services to start automatically after a reboot.| `chkconfig nfs on`                                    |
| **Status Reporting** | Writes messages/logs about the operation's outcome.  | `echo "..." > /path/to/log.msg`                       |

### Step-by-Step Configuration Flow

Let's trace the journey of setting up an NFS server again to understand how these modules fit in:

```mermaid
sequenceDiagram
    participant GUIFrame as NFS Server GUI (nfsserver.java)
    participant Decrypter as Decrypter (Chapter 3)
    participant NFSModule as NFS Server Module (nfs-server.sh)
    participant OS as Operating System
    participant ConfigFiles as Configuration Files (e.g., /etc/exports)
    participant Firewall as Firewall (iptables)
    participant LogFile as Status Log File (.msg)

    GUIFrame->>Decrypter: Decrypt nfs-server.sh.des
    Decrypter->>NFSModule: Create temporary nfs-server.sh
    GUIFrame->>OS: Execute nfs-server.sh with user input
    NFSModule->>OS: Check root user
    NFSModule->>OS: Create/chmod shared directory
    NFSModule->>ConfigFiles: Add share entry to /etc/exports
    NFSModule->>Firewall: Add iptables rule for NFS (port 2049)
    NFSModule->>OS: Restart NFS services (nfs, nfslock, rpcbind)
    NFSModule->>OS: Enable NFS services on boot (chkconfig)
    NFSModule->>LogFile: Write "NFS Server configured successfully!"
    OS-->>NFSModule: Commands completed
    NFSModule-->>GUIFrame: Script finished
    GUIFrame->>LogFile: Read status from log
    GUIFrame->>User: Display "NFS Server configured!"
    GUIFrame->>OS: Delete temporary nfs-server.sh
```

**Explanation of the Flow:**
1.  **GUI Initiation:** The `NFS Server GUI` (part of [Graphical User Interface (GUI) Frames](02_graphical_user_interface__gui__frames_.md)) collects your input.
2.  **Secure Execution:** It then uses the [Secure Script Execution Layer](03_secure_script_execution_layer_.md) to decrypt and run the `nfs-server.sh` script, passing your input as arguments.
3.  **Module Takes Over:** The `nfs-server.sh` script (our **Network Service Configuration Module**) starts executing.
4.  **System Interaction:** It interacts directly with the `Operating System` to:
    *   Modify relevant `Configuration Files` (like `/etc/exports`).
    *   Adjust the `Firewall` (`iptables`).
    *   Start and enable services.
5.  **Status Reporting:** Throughout its execution, the script writes status messages to a designated `Status Log File`. This is an example of [File-based Inter-process Communication (IPC)](06_file_based_inter_process_communication__ipc__.md).
6.  **User Feedback:** After the script finishes, the `GUI Frame` reads the final message from the `Log File` and displays it to you.
7.  **Cleanup:** The temporary `nfs-server.sh` script is removed.

## Code Spotlight: `nfs-server.sh`

Let's look at the `nfs-server.sh` script itself, which is a prime example of a **Network Service Configuration Module**. Remember, this is a simplified view to highlight key actions.

### 1. Root User Check

Almost all configuration modules start by ensuring the script is run with `root` privileges, which are required for making system-wide changes.

```bash
#!/bin/bash
# File: configuration codes/nfs-server.sh (simplified)

chk=`whoami` # Check who is running the script

if [[ $chk == "root" ]]
then
	echo "User is root.">/etc/Network_Builder_V0.1/logs/NFS/nfsk.msg
else
	# If not root, log an error and exit
	echo "Administrative privilege required...">>/etc/Network_Builder_V0.1/logs/NFS/nfsk.msg
	exit
fi
```
**What this code does:** This ensures that only authorized users (the `root` user) can make critical system changes. If not `root`, it writes an error message to a log file (`nfsk.msg`) and stops.

### 2. Accepting User Input

The script receives the information you typed into the GUI frame as "arguments" when it's launched.

```bash
# File: configuration codes/nfs-server.sh (simplified)
# ... (root check) ...

# These variables store the values passed from the GUI
ip=$1      # Example: 192.168.1.0 (Network IP)
nt=$2      # Example: 24 (Netmask in CIDR, e.g., /24)
acsp=$3    # Example: rw (Read/Write access)
pd=$4      # Example: /srv/nfs/share (Path to be shared)

# ... (rest of script) ...
```
**What this code does:** When the `nfs-server.sh` script is executed (e.g., `bash nfs-server.sh 192.168.1.0 24 rw /srv/nfs/share`), `$1` gets `192.168.1.0`, `$2` gets `24`, and so on. This is how the GUI's choices are fed into the script.

### 3. Setting Up the Shared Directory

This part creates the directory that will be shared via NFS and sets its permissions.

```bash
# File: configuration codes/nfs-server.sh (simplified)
# ... (input variables) ...

if [[ ! -e $pd ]] # Check if the directory doesn't exist
then
	mkdir $pd # Create the directory
	echo "The directory is created.">>/etc/Network_Builder_V0.1/logs/NFS/nfsk.msg
else
	echo "The directory is already exist.">>/etc/Network_Builder_V0.1/logs/NFS/nfsk.msg
fi

chmod 777 $pd # Set full permissions (read, write, execute for everyone)
```
**What this code does:** It ensures the directory specified by the user (`$pd`) exists. If not, it creates it. Then, it sets broad permissions (`chmod 777`) on the directory so that NFS clients can access it.

### 4. Modifying `/etc/exports`

This is the core configuration file for the NFS server. The script adds an entry to tell the server what directory to share, with whom, and with what permissions.

```bash
# File: configuration codes/nfs-server.sh (simplified)
# ... (directory setup) ...

# Construct the entry for /etc/exports
# Example: /srv/nfs/share 192.168.1.0/24(rw,sync)
a=`grep "$pd	$ip/$nt($acsp,sync)" /etc/exports`

if [[ -z $a ]] # If the entry doesn't already exist
then
	echo "$pd	$ip/$nt($acsp,sync)" >> /etc/exports # Add it to /etc/exports
fi
```
**What this code does:** It checks if the specific share configuration (path, client network, and permissions) is already in `/etc/exports`. If not, it appends the new configuration line to the file, making the directory available for sharing.

### 5. Configuring the Firewall (`iptables`)

To allow NFS traffic, specific ports need to be opened on the server's firewall. NFS primarily uses TCP port 2049.

```bash
# File: configuration codes/nfs-server.sh (simplified)
# ... (etc/exports modification) ...

# Remove a general reject rule if it blocks NFS
temp=`iptables -L INPUT|grep "reject-with icmp-host-prohibited"`
if [[ -n $temp ]]; then
	iptables -t filter -D INPUT -j REJECT --reject-with icmp-host-prohibited
fi

# Add a rule to accept incoming traffic on port 2049 (NFS)
temp=`iptables -L INPUT|grep "tcp dpt:nfs"`
if [[ -z $temp ]]; then
	iptables -t filter -A INPUT -p tcp --dport 2049 -j ACCEPT
fi

service iptables save>>/etc/Network_Builder_V0.1/logs/NFS/nfsk.msg # Save firewall rules
```
**What this code does:** It first checks for a common `REJECT` firewall rule that might block all traffic and removes it if found (this is a common step to ensure specific `ACCEPT` rules can work). Then, it adds a rule to the `INPUT` chain of `iptables` to explicitly allow incoming TCP traffic on port 2049 (the standard NFS port). Finally, it saves these new firewall rules.

### 6. Managing Services

After configuration changes, the NFS services need to be restarted to apply the new settings, and enabled to start automatically on system boot.

```bash
# File: configuration codes/nfs-server.sh (simplified)
# ... (firewall configuration) ...

# Restart NFS related services
service nfs restart>>/etc/Network_Builder_V0.1/logs/NFS/nfsk.msg
service nfslock restart>>/etc/Network_Builder_V0.1/logs/NFS/nfsk.msg
service rpcbind restart>>/etc/Network_Builder_V0.1/logs/NFS/nfsk.msg

# Enable services to start automatically on boot
chkconfig nfs on
chkconfig nfslock on
chkconfig rpcbind on

# Log the status of enabled services
chkconfig --list nfs>>/etc/Network_Builder_V0.1/logs/NFS/nfsk.msg
# ... (more chkconfig --list for nfslock and rpcbind) ...
```
**What this code does:** It restarts the `nfs`, `nfslock`, and `rpcbind` services to make sure the new `/etc/exports` configuration is loaded. It also uses `chkconfig` to ensure these services will automatically start whenever the system boots up, making the NFS share persistent. All these actions are logged to `nfsk.msg`.

## Other Configuration Modules

`shellnetbuilder` contains many similar **Network Service Configuration Modules**, each tailored for a specific service:

*   **`dhcp.sh`**: Configures a DHCP server, managing IP address leases and network settings for clients.
*   **`dns.sh`**: Sets up a DNS server (Bind), creating zone files and managing domain name resolution.
*   **`nameserver.sh`**: Updates existing DNS zone files.
*   **`http.sh`**: Configures an HTTP web server (Apache), including virtual hosts and content directories.
*   **`ftp.sh`**: Sets up an FTP server (vsftpd), handling file transfers and security contexts (SELinux).
*   **`nat.sh`**: Configures Network Address Translation (NAT) using `iptables`, allowing private networks to access the internet.
*   **`dnsupdatedhcp.sh`**: Updates DHCP configuration to include DNS server information or fixed IP assignments.
*   **`nfs-client.sh`**: Configures a machine to act as an NFS client, mounting remote NFS shares (as discussed in [Chapter 2: Graphical User Interface (GUI) Frames](02_graphical_user_interface__gui__frames_.md)).

Even `wellknwnport.sh` acts as a module, though its purpose is information retrieval (finding service names for a given port) rather than configuration. Each of these scripts follows the general pattern of taking input, making system changes, and reporting status.

## Summary and What's Next

In this chapter, we explored the **Network Service Configuration Modules**, which are the specialized shell scripts that form the core intelligence of `shellnetbuilder`. We learned that:
*   They automate complex network setup tasks, making them easier and more reliable.
*   Each module is a specialized script (like `nfs-server.sh`) designed for a specific service.
*   They take input from the GUI, modify configuration files, manage firewall rules, and control service lifecycles on RHEL-based operating systems.
*   They report their actions and outcomes through log files, which are then displayed back to the user via the GUI.

These modules effectively translate your user-friendly clicks into powerful, precise system commands.

Now that we understand how specific network services are configured, what if we just want to start, stop, or check the status of a service without reconfiguring it entirely? This leads us to the next chapter, which focuses on managing the running state of these services.

[Chapter 5: Service Lifecycle Management Scripts](05_service_lifecycle_management_scripts_.md)

---

<sub><sup>**References**: [[1]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/clienttools/nfs-client.sh), [[2]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/clienttools/wellknwnport.sh), [[3]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/configuration%20codes/dhcp.sh), [[4]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/configuration%20codes/dns.sh), [[5]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/configuration%20codes/dnsupdatedhcp.sh), [[6]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/configuration%20codes/ftp.sh), [[7]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/configuration%20codes/http.sh), [[8]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/configuration%20codes/nameserver.sh), [[9]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/configuration%20codes/nat.sh), [[10]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/configuration%20codes/nfs-server.sh), [[11]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/configuration%20codes/nfss.sh)</sup></sub>
