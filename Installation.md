Installing FileWatcher is as simple as extracting the release zip file to the system. No other installation steps are needed as the application was designed to be portable.
### Install as a Windows service
FileWatcher can be installed as a Windows service to allow for monitoring of files and folders when a user is not logged into the machine.

The easiest way to install FileWatcher as a service is to use [NSSM](https://nssm.cc/). Once NSSM is downloaded, you can run the following steps to install FileWatcher as a service:

1. Open a Windows command prompt.
2. Navigate to the NSSM folder.
3. Run the following command: ``nssm install FileWatcher``.
4. When the NSSM window appears, use the following settings:

| Name | Value |
| ---- | ----- |
| Path | Path to the FileWatcher executable (fw.exe). |
| Startup Directory | Folder containing the FileWatcher executable. |
| Arguments | see [[Arguments]] |

The above are all that is needed. You can complete the details and Log on tabs as you see fit (I highly recommend you ensure the service Startup Type is set to 'Automatic' so the service automatically starts on Windows startup.)