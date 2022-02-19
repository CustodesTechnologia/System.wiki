Welcome to the System wiki!

Access to the test server hardware requires the use of SSH keys.

This page is a fairly complete explanation.
https://system.cs.kuleuven.be/cs/system/security/ssh/setupkeys/putty-with-key.html


Refer to it if you must, but here is the basic steps restated:


I will summarize the steps below to make it even more basic for you.

1.  On your local PC, run puttygen.exe  (this is not PuTTY, but their complementary tool for generating keys)  Download puttygen.exe the same place you got PuTTY.  I'd recommend going to the source of all PuTTY:  https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

Find `puttygen` for your platform.

Execute `puttygen`

2. Click the button "Generate"

Wiggling the mouse in the blank area will create entropy to aid the generation (faster) of the keys.

3. Passphrase

After the keys are generated, enter a passphrase.  Make the passphrase as easy to remember and difficult to guess as possible.  Longer is better.

4. Copy public key to a file

Select all of the text in the box labeled "Public key for pasting into OpenSSH authorized_keys file" (near the top of the window) by dragging the cursor. Right-click over the selection and choose Copy. Finally, click the "Save private key" button to save the private key to a file (Figure 3).
This is the first file you are saving.  You can literally just use notepad.   Copy from the text-window, Paste into notepad.  Save it.

5. Save the Private key.

Use the button in `puttygen` to Save the Private Key.  Save it to a file on your PC.  Remember where you put it.

This is the second "file" you are saving.

6.  Send the admin the Public Key you copied in step 4.  You can safely email it to the admin.  It's the public key.
Do not ever send anyone the Private Key file.  Keep it private on your local PC.

7. After the admin has copied the data for you into your shell account then the next steps are what you do with PuTTY.  You're done with `puttygen`.

8.  Start PuTTY.  Define a new session as follows:

10.   Under the "Host name (or IP address)" field put the IP address the admin gave you.

11.   Click the radio dial for "SSH" connection.

12.   For the PORT NUMBER, use the port number the admin gave you.

13. Under the configuration:   Connection > Data, for the field "Auto-Login Username" use the username the admin gave you.

13. Under the configuration:  Connection > SSH > Auth   Find the field for "Private key file for authentication"  Use the Browse button to locate the PRIVATE keyfile you saved in step 5.

14. Select the configuration menu "Session"  

You should now see your general session configuration (SSH radio dial, port number set, IP address of remote host set)

Give the session a name in the "Saved Sessions" field.  Type in the name there.

15. Press "Save"

In the future to connect to the server with that Session configuration.  Select it from the list, press Load, then Connect.

It should prompt you for the passphrase you created for the key and then upon success log you into the server.
