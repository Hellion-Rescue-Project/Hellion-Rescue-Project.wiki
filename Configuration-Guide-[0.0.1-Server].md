## This guide is for Configuring a Server in 0.0.1. It may be outdated after future updates.
### Warning: 0.0.1 is a highly unstable tech demo meant to showcase the ability to modify game files. It is not meant for extended use.

***

Once you have a server set up, it can be greatly helpful to configure it to your needs. This guide will go over how to do this, and what each option means.

To start, follow the below steps to open the server configuration file.

1. Shut down your server if it is running.
1. Navigate to your Hellion Rescue Project server directory.
1. Open the file named GameServer.ini in any text editor.

![](https://github.com/zorkind/Hellion-Rescue-Project/blob/master/.github/GameServer_Modified.png)


I'll be dividing these options into two segments: Server options, and Game options. I'll be leaving out the more obvious ones, in order to keep this reasonably short.

#### Server Options

Server Options are related to how the server operates.

Game_Client_Port: The port clients connect to the server with.

Status_Port: The port which clients use for server status.

IP_Address: The primary IP address of your server.

Server_Admins: Decides who can use admin commands through the F2 menu. Can either be listed as Steam IDs separated by a comma (Example: 
12345678,12332177), or a single star (*) for all users to be admin.

Save_Interval: The number of seconds between each server save (-1 to disable autosaving).

Server_Restart_Time: The number of seconds between each server restart (-1 to disable autorestarting).

Print_Debug_Objects: I'm... not sure what it does. I think its something related to development, though, so I'd recommend you leave it as default (False).

Max_Angular_Velocity_Per_Axis: Again, not sure what this does. My best guess is something related to rotation though, which might actually be useful, so if anyone knows please tell!

#### Game Options

Game options are primarily modifiers to existing game mechanics.

TODO