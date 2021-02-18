## This is a complete guide to downloading and installing 0.0.1 Server files. It may be outdated after future updates.
### Warning: 0.0.1 is a highly unstable tech demo meant to showcase the ability to modify game files. It is not meant for extended use.

***

For the Server to be operational you need to take some steps:

1. **[.NET Core Runtime 3.1.6](https://dotnet.microsoft.com/download/dotnet-core/thank-you/runtime-aspnetcore-3.1.6-windows-hosting-bundle-installer)**

   The link will be compatible with any Windows machine x86 or x64, but you can check out the rest of the builds in this link:
[Other download links](https://dotnet.microsoft.com/download/dotnet-core/3.1)

1. **[C++ Redistributable 2017/2019](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads)**:
Click on the version that is best for your machine architecture. The server doesn't run in ARM, however, so it must be x86 or x64.

1. Download the Server files from [here](https://github.com/zorkind/Hellion-Rescue-Project/releases/download/0.0.1/Client_win64.zip)
1. Open the server folder and open the GameServer.ini using any text editor. Change the Name of the server if you wish and set the ports. Remember that the status_port you set will create another 1 number up from that dynamically.

#### This is all you need to do to run a private server. If you want others to be able to connect, you still need to complete the following steps.

5. Open those **ports** in your **router/network** and **firewall**.
1. Run the executable as **ADMINISTRATOR**, it will not function without full permissions. You can either right click on the file and Run as Administrator, or use the Compatibility Wizard to set that permanently.