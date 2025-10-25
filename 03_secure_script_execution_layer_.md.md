# Chapter 3: Secure Script Execution Layer

In [Chapter 2: Graphical User Interface (GUI) Frames](02_graphical_user_interface__gui__frames_.md), we learned how friendly windows let you tell `shellnetbuilder` what network tasks to perform. You click buttons and type in information. But what happens *after* you click "Save" or "Apply"? How does the application actually make those changes to your system?

Imagine you have a set of very important, secret blueprints for building complex structures. You wouldn't leave them lying around where anyone could see or change them, right? You'd keep them locked away in a secure vault.

In `shellnetbuilder`, the **Secure Script Execution Layer** acts like that secure vault. It protects the vital instructions (our configuration scripts) that make changes to your network.

## What Problem Does It Solve?

Network configuration scripts are powerful. They can change critical settings, start services, and modify how your computer connects to the internet. If these scripts were easily readable or editable by anyone, it could lead to:

1.  **Accidental Damage:** Someone might accidentally change a script, breaking your network.
2.  **Malicious Tampering:** Someone with bad intentions could modify a script to harm your system or steal information.
3.  **Confidentiality Breach:** The scripts might contain sensitive details about your network setup that you don't want exposed.

The Secure Script Execution Layer solves these problems by ensuring that the sensitive logic within the shell scripts is kept **confidential** (hidden from unauthorized viewing) and **protected** from unauthorized changes when not actively in use.

Let's continue with our example of setting up an NFS Client:

**Use Case: Securely Setting up an NFS Client**
1.  In [Chapter 2](02_graphical_user_interface__gui__frames_.md), you clicked "Save" in the NFS Client Setup Frame.
2.  This action needs to run a special script, `nfs-client.sh`, to do the actual configuration.
3.  Instead of just running a visible script, the Secure Script Execution Layer steps in.
4.  It first **decrypts** the hidden version of `nfs-client.sh` (which might be called `nfs-client.sh.des`) into a temporary, readable script.
5.  It then **executes** this decrypted script.
6.  Immediately after, it **deletes** the temporarily decrypted script, ensuring it's not left exposed.

This way, the `nfs-client.sh` script (and all other critical scripts) are only visible and executable for the brief moment they are needed, keeping them safe most of the time.

## The Secure Vault: How it Works

The core idea of this layer is simple: **Hide the scripts when they're not running, and only reveal them temporarily when needed.**

Here's how it generally works:

| Component     | What it Does                                          |
| :------------ | :---------------------------------------------------- |
| **Encrypter** | Takes a regular script and scrambles its content, turning it into a secret, unreadable file (like locking a blueprint in a vault). |
| **Decrypter** | Takes a scrambled script and unscrambles it, making it readable and executable again (like unlocking the vault to use the blueprint). |
| **Shell Scripts (`encr.sh`, `decr.sh`)** | Helper scripts that use the `Encrypter` and `Decrypter` to process many scripts at once. |

### The Lifecycle of a Secret Script

```mermaid
sequenceDiagram
    participant Developer as Developer
    participant Encrypter as Encrypter.java
    participant GUIFrame as GUI Frame (e.g., nfsclient.java)
    participant Decrypter as Decrypter.java
    participant OS as Operating System
    participant Script as Shell Script (e.g., nfs-client.sh)

    Developer->>Encrypter: "Encrypt nfs-client.sh"
    Encrypter->>Developer: Creates `nfs-client.sh.des` (encrypted)
    Note over Encrypter: Stored securely in the application
    
    GUIFrame->>Decrypter: "Decrypt nfs-client.sh.des"
    Decrypter->>GUIFrame: Creates `nfs-client.sh` (temporary, decrypted)
    GUIFrame->>OS: Execute `nfs-client.sh`
    OS->>Script: Runs the configuration commands
    Script-->>OS: Operation complete
    GUIFrame->>OS: Delete `nfs-client.sh` (cleanup)
```
**Explanation of the Flow:**
1.  **At Setup Time:** The `Developer` (or an installation script) uses the `Encrypter.java` program to take all the important shell scripts (like `nfs-client.sh`) and turn them into encrypted files (e.g., `nfs-client.sh.des`). These encrypted files are then included with the `shellnetbuilder` application.
2.  **When You Use the App:** When you click a button in a [Graphical User Interface (GUI) Frame](02_graphical_user_interface__gui__frames_.md), like "Save" for NFS Client, the `GUIFrame` first tells `Decrypter.java` to unlock the specific script (`nfs-client.sh.des`).
3.  **Temporary Decryption:** `Decrypter.java` creates a temporary, readable version of the script (`nfs-client.sh`).
4.  **Execution:** The `GUIFrame` then tells the `Operating System` to run this temporary `nfs-client.sh` script, performing the actual network configuration.
5.  **Cleanup:** As soon as the script has finished its job, the `GUIFrame` immediately tells the `Operating System` to delete the temporary decrypted script. This ensures the "secret blueprint" is safely locked away again.

## Code Spotlight: The Encrypter and Decrypter

The heart of this secure layer lies in two Java programs: `Encrypter.java` and `Decrypter.java`. They use a standard encryption technique called DES (Data Encryption Standard) with a shared secret key (a simple "password") to scramble and unscramble the script files.

### 1. The `Encrypter.java` - Hiding the Secrets

This program takes an original script file and creates an encrypted version with a `.des` extension.

```java
// File: Java Source Code/Encrypter.java (simplified)
import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import javax.crypto.Cipher; // For encryption magic!
import javax.crypto.spec.SecretKeySpec; // To handle our secret key

public class Encrypter implements Runnable {
    File inputFile, outputFile; // Our original and encrypted files

    public Encrypter(File in, File outDir) {
        inputFile = in;
        // Output file will be original name + ".des"
        outputFile = new File(outDir.getAbsolutePath() + "/" + inputFile.getName() + ".des");
    }

    public void run() {
        encrypt(); // Start the encryption process
    }

    public void encrypt() {
        try {
            FileInputStream fis = new FileInputStream(inputFile);
            FileOutputStream fos = new FileOutputStream(outputFile);

            byte key[] = "abcdEFGH".getBytes(); // Our secret 'password' (8 characters)
            SecretKeySpec secretKey = new SecretKeySpec(key, "DES");

            Cipher encryptor = Cipher.getInstance("DES/ECB/PKCS5Padding");
            encryptor.init(Cipher.ENCRYPT_MODE, secretKey); // Prepare for encryption

            byte[] buffer = new byte[10240];
            int bytesRead;
            while ((bytesRead = fis.read(buffer)) != -1) {
                byte[] output = encryptor.update(buffer, 0, bytesRead);
                if (output != null) fos.write(output);
            }
            byte[] finalOutput = encryptor.doFinal(); // Finish encryption
            if (finalOutput != null) fos.write(finalOutput);

            fis.close();
            fos.close();
        } catch (Exception e) {
            // Handle errors
        }
    }

    public static void main(String[] args) {
        // When you run `java Encrypter original_script.sh .`
        // args[0] is "original_script.sh", args[1] is "." (current directory)
        new Thread(new Encrypter(new File(args[0]), new File(args[1]))).start();
    }
}
```
**What this code does:**
1.  The `Encrypter` takes two pieces of information: the script file to encrypt (`inputFile`) and the directory where the encrypted version should be saved (`outputFile`).
2.  The most important part is the `byte key[] = "abcdEFGH".getBytes();`. This is the *secret password* used to scramble the script. Without this exact password, no one can easily unscramble the script.
3.  `Cipher.getInstance("DES/ECB/PKCS5Padding")` tells Java to use the DES encryption algorithm.
4.  The `encryptor.init(Cipher.ENCRYPT_MODE, secretKey)` prepares the cipher to encrypt using our secret key.
5.  It then reads the script file piece by piece, encrypts each part using `encryptor.update()`, and writes the scrambled data to a new file with `.des` added to its name.

### 2. The `Decrypter.java` - Unlocking the Secrets

This program does the opposite: it takes an encrypted `.des` file and turns it back into a readable script file.

```java
// File: Java Source Code/Decrypter.java (simplified)
import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import javax.crypto.Cipher; // For decryption magic!
import javax.crypto.spec.SecretKeySpec; // To handle our secret key

public class Decrypter implements Runnable {
    File inputFile, outputFile; // Our encrypted and decrypted files

    public Decrypter(File in, File outDir) {
        inputFile = in;
        // Output file name is original name (without .des)
        String fileNameWithoutDes = inputFile.getName().substring(0, inputFile.getName().length() - 4);
        outputFile = new File(outDir.getAbsolutePath() + "/" + fileNameWithoutDes);
    }

    public void run() {
        decrypt(); // Start the decryption process
    }

    public void decrypt() {
        try {
            FileInputStream fis = new FileInputStream(inputFile);
            FileOutputStream fos = new FileOutputStream(outputFile);

            byte key[] = "abcdEFGH".getBytes(); // The SAME secret 'password' as the Encrypter!
            SecretKeySpec secretKey = new SecretKeySpec(key, "DES");

            Cipher decryptor = Cipher.getInstance("DES/ECB/PKCS5Padding");
            decryptor.init(Cipher.DECRYPT_MODE, secretKey); // Prepare for decryption

            byte[] buffer = new byte[10240];
            int bytesRead;
            while ((bytesRead = fis.read(buffer)) != -1) {
                byte[] output = decryptor.update(buffer, 0, bytesRead);
                if (output != null) fos.write(output);
            }
            byte[] finalOutput = decryptor.doFinal(); // Finish decryption
            if (finalOutput != null) fos.write(finalOutput);

            fis.close();
            fos.close();
        } catch (Exception e) {
            // Handle errors
        }
    }

    public static void main(String[] args) {
        // When you run `java Decrypter encrypted_script.sh.des .`
        new Thread(new Decrypter(new File(args[0]), new File(args[1]))).start();
    }
}
```
**What this code does:**
1.  The `Decrypter` is very similar to the `Encrypter`, but it works in reverse. It takes an encrypted file (`.des`) and a directory.
2.  It uses the **exact same secret password** (`"abcdEFGH"`) to prepare the `Cipher` for decryption using `decryptor.init(Cipher.DECRYPT_MODE, secretKey)`.
3.  It reads the encrypted file, unscrambles it piece by piece, and writes the readable content to a new file, removing the `.des` extension.

### 3. Orchestrating Encryption/Decryption with Shell Scripts (`encr.sh`, `decr.sh`)

To make it easy to encrypt or decrypt many scripts at once, `shellnetbuilder` uses simple shell scripts that loop through all the relevant files.

**The `encr.sh` script (for initial setup):**

```bash
# File: lockfls/encr.sh (simplified)
p=`pwd` # 'p' will store the current directory
java Encrypter dhcp.sh $p # Encrypt dhcp.sh, output to current directory
java Encrypter dhcps.sh $p # Encrypt dhcps.sh
java Encrypter dnsupdatedhcp.sh $p # And so on...
# ... many more java Encrypter commands ...
rm -f dhcp.sh dns.sh http.sh # Delete the original (unencrypted) scripts
# ... many more rm -f commands ...
```
**What this script does:** This script is typically run once during the application's setup. It systematically calls `Encrypter.java` for each shell script that needs to be protected. After encryption, it removes the original, unencrypted shell scripts, leaving only their encrypted `.des` versions behind.

**The `decr.sh` script (used during execution, or for debugging):**

```bash
# File: lockfls/decr.sh (simplified)
p=`pwd` # 'p' will store the current directory
java Decrypter dhcp.sh.des $p # Decrypt dhcp.sh.des
java Decrypter dhcps.sh.des $p # Decrypt dhcps.sh.des
java Decrypter dnsupdatedhcp.sh.des $p # And so on...
# ... many more java Decrypter commands ...
rm -f dhcp.sh.des dns.sh.des http.sh.des # Delete the encrypted .des files
# ... many more rm -f commands ...
```
**What this script does:** This script is similar to `encr.sh` but calls `Decrypter.java` for each encrypted script. While it can be used for batch decryption, in `shellnetbuilder`'s normal operation, the GUI frames call `Decrypter.java` for *individual* scripts as needed, followed by immediate cleanup. The `rm -f` commands here are for a full cleanup scenario, but in runtime, only the temporarily decrypted script is removed.

### 4. How the GUI Triggers Decryption and Execution

Let's revisit a snippet from `mainwindow.java` (Chapter 1) or `nfsclient.java` (Chapter 2) to see this layer in action:

```java
// From mainwindow.java or nfsclient.java (simplified action listener)
// ... inside a button's actionPerformed method ...
                final String dir = System.getProperty("user.dir"); // Get current directory

                // 1. Decrypt the script
                String unixCommand = "java Decrypter dhcp.sh.des " + dir;
                runShellScript(unixCommand); // This runs Decrypter.java
                
                // Now, dhcp.sh is temporarily available in 'dir'

                // 2. Execute the decrypted script
                unixCommand = "bash dhcp.sh"; // Or specific script for NFS: "bash nfs-client.sh ..."
                runShellScript(unixCommand); // This runs the actual configuration commands

                // 3. Clean up (delete the decrypted script)
                unixCommand = "rm -f dhcp.sh";
                runShellScript(unixCommand);

                // 4. Launch the GUI frame for user interaction
                new dhcpframe().setVisible(true); // Or display status
// ...
```
**What this code does:**
1.  When a button is clicked, the application first constructs a command to run `Decrypter.java`, targeting the specific encrypted script (e.g., `dhcp.sh.des`). The `runShellScript` helper method then executes this command. This creates a temporary, readable `dhcp.sh` file.
2.  Next, it constructs another command to execute the newly decrypted script (`bash dhcp.sh`). This is where the real network configuration happens.
3.  Immediately after the configuration script runs, a command is issued (`rm -f dhcp.sh`) to delete the temporary, decrypted script. This is crucial for security.
4.  Finally, the appropriate GUI frame is shown or a status message is displayed to the user.

## Summary and What's Next

In this chapter, we explored the **Secure Script Execution Layer**, a critical part of `shellnetbuilder` that acts as a protective vault for our sensitive network configuration instructions. We learned:

*   Why security is essential for powerful scripts (preventing accidental changes, malicious tampering, and information leaks).
*   How `Encrypter.java` hides scripts by scrambling their content.
*   How `Decrypter.java` temporarily reveals them using the same secret key when they're needed.
*   The lifecycle of a script: encrypted at rest, briefly decrypted for execution, and then immediately removed.

This layer ensures that `shellnetbuilder` not only makes network configuration easy but also keeps the underlying operations safe and confidential.

Now that we understand how scripts are securely managed and executed, the next step is to dive into the content of these powerful scripts themselves. What commands do they contain? How do they actually configure network services?

Let's move on to the next chapter, where we will explore the details of these **Network Service Configuration Modules**.

[Chapter 4: Network Service Configuration Modules](04_network_service_configuration_modules_.md)

---

<sub><sup>**References**: [[1]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/Java%20Source%20Code/Decrypter.java), [[2]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/Java%20Source%20Code/Encrypter.java), [[3]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/client%20tool%20java%20source%20code/Decrypter.java), [[4]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/client%20tool%20java%20source%20code/Encrypter.java), [[5]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/lockfls/Decrypter.java), [[6]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/lockfls/Encrypter.java), [[7]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/lockfls/decr.sh), [[8]](https://github.com/arnabnandy7/shellnetbuilder/blob/72b50839e38bc6116b7701eda379ad35eb8882cf/lockfls/encr.sh)</sup></sub>
