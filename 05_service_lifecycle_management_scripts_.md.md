# Chapter 5: Service Lifecycle Management Scripts

In [Chapter 4: Network Service Configuration Modules](04_network_service_configuration_modules_.md), we learned how `shellnetbuilder` uses smart shell scripts to completely set up complex network services like NFS or DHCP. That's like building a brand new house from the ground up!

But what if you've already built your house (configured your service), and you just need to turn the lights on or off, or check if the heating is running? You don't rebuild the whole house every time!

In `shellnetbuilder`, **Service Lifecycle Management Scripts** are like your universal remote control for network services. They allow you to easily start, stop, restart, or simply check the current running status of critical services without having to reconfigure everything.

## What Problem Do These Scripts Solve?

Once a network service (like an HTTP web server or an FTP file server) is configured and running, you often need to manage its operational state. Manually doing this involves:
*   Knowing the exact `service` or `systemctl` commands for each different service (e.g., `service httpd stop`, `service nfs restart`).
*   Remembering the correct output to interpret if a service is running or stopped.
*   Performing these actions quickly and reliably, especially for multiple services.

**Service Lifecycle Management Scripts** simplify these tasks by:
1.  **Providing Quick Control:** One command or click can stop or start a service.
2.  **Giving Clear Status:** They provide immediate feedback on whether a service is running or stopped.
3.  **Automating Common Actions:** They encapsulate the necessary commands for each service, reducing manual effort and errors.

Let's consider a common scenario:

**Use Case: Checking the Status of Your DHCP Server**
1.  You've previously set up a DHCP server using `shellnetbuilder`.
2.  Now, you want to confirm if the DHCP server is currently active and providing IP addresses.
3.  Instead of typing `service dhcpd status` into a terminal, you'll use `shellnetbuilder`.
4.  You'll select an option (perhaps a "Status Check" button for DHCP).
5.  `shellnetbuilder` will run a specific **Service Lifecycle Management Script** (e.g., `dhcps.sh`).
6.  This script will query the system, determine the DHCP server's status, and then display a clear "DHCP Status: Running" or "DHCP Status: Stopped" message back to you in the application.

This provides instant, easy-to-understand feedback on your network services.

## The Universal Remote: How it Works

These scripts are simple but powerful shell scripts. They primarily use the `service` command (common on RHEL-based systems) to interact with background network programs (daemons).

Here's what they generally do:

| Function          | Description                                           | Example Command               |
| :---------------- | :---------------------------------------------------- | :---------------------------- |
| **Stop Service**  | Halts a running service.                              | `service httpd stop`          |
| **Start Service** | Initiates a stopped service.                          | `service named start`         |
| **Restart Service** | Stops and then immediately starts a service.        | `service nfs restart`         |
| **Query Status**  | Checks if a service is currently active.              | `service dhcpd status`        |
| **Stop All**      | Stops multiple critical services simultaneously.      | (Orchestrates multiple `stop` commands) |

### Step-by-Step Status Check Flow (e.g., for NFS)

Let's trace what happens when you want to check the status of NFS services using `nfss.sh`:

```mermaid
sequenceDiagram
    participant User as User
    participant GUIFrame as GUI Frame (e.g., NFS Status Window)
    participant Decrypter as Decrypter (Chapter 3)
    participant NFSStatusScript as NFS Status Script (nfss.sh)
    participant OS as Operating System
    participant StatusFile as Status Output File (.status)

    User->>GUIFrame: Clicks "Check NFS Status"
    GUIFrame->>Decrypter: Decrypt nfss.sh.des
    Decrypter->>NFSStatusScript: Create temporary nfss.sh
    GUIFrame->>OS: Execute nfss.sh
    NFSStatusScript->>OS: Attempts to stop NFS services
    OS-->>NFSStatusScript: Returns command output (e.g., "[ OK ]")
    NFSStatusScript->>StatusFile: Writes "NFS Status: Running" or "NFS Status: Stopped"
    GUIFrame->>StatusFile: Reads status message
    GUIFrame->>User: Displays NFS Status
    GUIFrame->>OS: Delete temporary nfss.sh
```

**Explanation of the Flow:**
1.  **User Initiates:** You click a button in the `shellnetbuilder` GUI.
2.  **Secure Execution:** The application uses the [Secure Script Execution Layer](03_secure_script_execution_layer_.md) to temporarily decrypt and launch the `nfss.sh` script.
3.  **Script Interacts with OS:** The `nfss.sh` script executes `service` commands to interact with the NFS services on the `Operating System`. It specifically attempts to stop the services.
4.  **Status Determination:** Based on the output of the `service stop` commands (specifically, if "OK" is found, which indicates the service was running and successfully stopped), the script determines the prior state of the service.
5.  **Reports Status:** The script then writes a clear status message (e.g., "NFS Status: Running") to a special `Status Output File` (like `/etc/Network_Builder_V0.1/logs/NFS/nfsk.status`). This is a simple form of [File-based Inter-process Communication (IPC)](06_file_based_inter_process_communication__ipc__.md).
6.  **GUI Displays:** The `GUI Frame` reads this status file and presents the information directly to you.
7.  **Cleanup:** The temporary `nfss.sh` script is removed.

## Code Spotlight: Service Management Scripts

Let's look at some examples of these specialized scripts, focusing on how they determine and report service status.

### 1. `nfss.sh` - NFS Service Status

This script determines the status of NFS services by attempting to stop them, and then reports their state.

```bash
#!/bin/bash
# File: configuration codes/nfss.sh

# Try to stop NFS, NFSLOCK, and RPCBIND services
# Store "OK" if found in output, otherwise empty
a=`service nfs stop|grep OK`
b=`service nfslock stop|grep OK`
c=`service rpcbind stop|grep OK`

# Check if ALL grep outputs were empty (meaning services were already stopped or failed to stop with "OK")
if [[ -z $a && -z $b && -z $c ]]
then
	echo "NFS Status: Stopped">/etc/Network_Builder_V0.1/logs/NFS/nfsk.status
else
	# If any grep output was NOT empty (meaning at least one service was running and stopped)
	echo "NFS Status: Running">/etc/Network_Builder_V0.1/logs/NFS/nfsk.status
	# Restart the services to ensure they are back to a running state if they were running
	service nfs start>>/dev/null
	service nfslock start>>/dev/null
	service rpcbind start>>/dev/null
fi
```
**What this code does:**
1.  It tries to stop the three main NFS-related services (`nfs`, `nfslock`, `rpcbind`).
2.  The output of each `stop` command is filtered by `grep OK`. If "OK" appears (meaning the service was running and successfully stopped), then variables `a`, `b`, or `c` will contain "OK". If the service was already stopped or didn't provide "OK" on stopping, the variable will be empty.
3.  The `if` statement checks: if *all* `a`, `b`, and `c` are empty (`-z`), it means the services were *not* running (or didn't respond with "OK" when stopped). In this case, it writes "NFS Status: Stopped" to the status file.
4.  Otherwise (`else` block), if *any* of `a`, `b`, or `c` contain "OK", it means at least one service *was running* before the stop attempt. The script then reports "NFS Status: Running" and immediately restarts all three services to bring them back up to their operational state. This ensures that if the service was running, it will continue to run after the status check.

### 2. `dhcps.sh` - DHCP Service Status

This script follows a similar pattern for the DHCP server service (`dhcpd`).

```bash
#!/bin/bash
# File: configuration codes/dhcps.sh

# Try to stop the DHCP server service
a=`service dhcpd stop|grep OK`

# Check if "OK" was found (meaning it was running and successfully stopped)
if [[ -z $a ]]
then
	echo "DHCP Status: Stopped">/etc/Network_Builder_V0.1/logs/DHCP/dhcpk.status
else
	# If "OK" was found, report "Running" and restart the service
	echo "DHCP Status: Running">/etc/Network_Builder_V0.1/logs/DHCP/dhcpk.status
	service dhcpd start>>/dev/null
fi
```
**What this code does:** This works just like `nfss.sh` but for the `dhcpd` service. It attempts to stop it. If the `stop` command indicated it was previously running and successfully stopped (by outputting "OK"), it reports "DHCP Status: Running" and restarts it. Otherwise, it reports "DHCP Status: Stopped".

### 3. Other Status Scripts

You'll find similar scripts for other services:
*   **`https.sh`**: For the HTTP web server (`httpd`).
*   **`ftps.sh`**: For the FTP server (`vsftpd`).
*   **`dnss.sh`**: For the DNS server (`named`).
*   **`clienttools/nfss.sh`**: A version for the NFS *client* (specifically checking `rpcbind` as a key component for client operations).

All these scripts follow the same logic: attempt to stop the service, use the output to infer its previous running state, write that state to a specific status file, and then potentially restart the service if it was found running.

### 4. `stopall.sh` - Stopping Everything

While not explicitly provided as a code snippet, `stopall.sh` (mentioned in the concept description) would conceptually be a script that orchestrates stopping multiple network services. It would simply contain a sequence of `service <servicename> stop` commands for all the services `shellnetbuilder` manages.

```bash
#!/bin/bash
# Conceptual Example: stopall.sh

echo "Stopping all services managed by ShellNetBuilder..." > /tmp/stopall.log

# Stop NFS related services
service nfs stop >> /tmp/stopall.log 2>&1
service nfslock stop >> /tmp/stopall.log 2>&1
service rpcbind stop >> /tmp/stopall.log 2>&1

# Stop HTTP service
service httpd stop >> /tmp/stopall.log 2>&1

# Stop FTP service
service vsftpd stop >> /tmp/stopall.log 2>&1

# Stop DNS service
service named stop >> /tmp/stopall.log 2>&1

# Stop DHCP service
service dhcpd stop >> /tmp/stopall.log 2>&1

echo "All specified services attempted to stop. Check /tmp/stopall.log for details."
```
**What this conceptual code does:** This script executes a `service stop` command for each major network service. This is useful for system maintenance or when you need to shut down all network-related functions temporarily. It typically logs its actions to a file for review.

## Summary and What's Next

In this chapter, we explored **Service Lifecycle Management Scripts**, the "universal remote" for `shellnetbuilder`. We learned that these specialized shell scripts allow you to:
*   Quickly and reliably check the status of various network services (like NFS, HTTP, DHCP).
*   Control their operational state (stop, and implicitly restart if they were running during a status check).
*   Streamline service management on RHEL-based systems, abstracting away complex terminal commands.

These scripts are critical for maintaining a stable network environment, providing immediate feedback and control over the services you've configured.

Now that we understand how these scripts interact with the operating system and report status, the next important question is: how does the GUI *get* those status messages or configuration results from these scripts? This leads us to how different parts of `shellnetbuilder` communicate with each other.

Let's move on to the next chapter, where we will dive into **File-based Inter-process Communication (IPC)**.

[Chapter 6: File-based Inter-process Communication (IPC)](06_file_based_inter_process_communication__ipc__.md)

---

<sub><sup>**References**: [[1]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/clienttools/nfss.sh), [[2]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/configuration%20codes/dhcps.sh), [[3]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/configuration%20codes/dnss.sh), [[4]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/configuration%20codes/ftps.sh), [[5]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/configuration%20codes/https.sh), [[6]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/configuration%20codes/nfss.sh)</sup></sub>
