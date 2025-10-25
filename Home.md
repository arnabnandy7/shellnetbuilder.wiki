# Tutorial: shellnetbuilder

The `shellnetbuilder` project is a **graphical tool** designed to *simplify network service management* on RHEL-based Linux systems. It allows users to easily configure and control essential services like DHCP, DNS, HTTP, FTP, NFS, and NAT through a *user-friendly interface*, removing the need for complex command-line operations. Critical configuration scripts are *securely encrypted* to protect their sensitive logic, with communication between the GUI and backend operations handled via *temporary log and status files*.


## Visual Overview

```mermaid
flowchart TD
    A0["Network Service Configuration Modules
"]
    A1["Graphical User Interface (GUI) Frames
"]
    A2["Secure Script Execution Layer
"]
    A3["File-based Inter-process Communication (IPC)
"]
    A4["Service Lifecycle Management Scripts
"]
    A5["Main Application Orchestrator
"]
    A5 -- "Launches & Coordinates" --> A1
    A1 -- "Orchestrates Decryption" --> A2
    A2 -- "Encrypts/Decrypts Config Sc..." --> A0
    A2 -- "Encrypts/Decrypts Lifecycle..." --> A4
    A1 -- "Executes Config Scripts" --> A0
    A1 -- "Executes Lifecycle Scripts" --> A4
    A0 -- "Writes Configuration Feedback" --> A3
    A4 -- "Writes Service Status" --> A3
    A1 -- "Reads Script Output" --> A3
```

## Chapters

1. [Main Application Orchestrator
](01_main_application_orchestrator_.md)
2. [Graphical User Interface (GUI) Frames
](02_graphical_user_interface__gui__frames_.md)
3. [Secure Script Execution Layer
](03_secure_script_execution_layer_.md)
4. [Network Service Configuration Modules
](04_network_service_configuration_modules_.md)
5. [Service Lifecycle Management Scripts
](05_service_lifecycle_management_scripts_.md)
6. [File-based Inter-process Communication (IPC)
](06_file_based_inter_process_communication__ipc__.md)

---
