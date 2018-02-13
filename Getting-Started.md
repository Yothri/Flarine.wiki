# Getting Started
Getting Flarine to work until your character is ingame is complicated. The most awkward part is modifying the actual GameClient to let it connect to your server instead of the official one.
But also setting up the server is not that easy as of Flarine's current state.

To make the Game Client connect to your server instead of the official one, we have to modify the Game Client. Luckily the host the client connects to is hard coded into the games code. Instead it is located in the strings.xml of the Android App Resources. The Official Europe Gateway Host Address used to be: http://gate-en.flyff-legacy.com/Api.ashx
To modify it you have to find a way to unpack, repack and re-sign the Android application. There is a nice tool called [APK-Studio](http://vaibhavpandey.com/apkstudio/) which provides this functionality. This makes it a little easier but basically what you need is the command-line tool apktool and utilities to sign a modified APK. Get more information about this in the internet.

If you have successfully unpacked the game client resources, navigate to `res/values` and open up the strings.xml with Notepad++ (or similar Text-Editor). Scroll down to almost the bottom of the file until you can find the entry `gateServerApiUrl`. This is the endpoint, the game connects to and communicates with. To simply test Flarine out you will have to set this to the host of your computer. It doesnt matter whether you run the app on your phone or BlueStacks or whatever the fuck is out there, your computer (which runs the servers later) has to be in the same network as the emulator or your phone, or when connecting from outside ports have to be forwarded to your machine. For now image your computer and your phone are in the same WiFi Network and your computer has the IP 192.168.0.10. Then you want to put the following host name: `http://192.168.0.10:80/gate`.
You can change port or endpoint in the Server Configuration but the above is default. By default the Gate, Login and Game- WebServer listen on Port 80 on Endpoints **gate**, **auth**, and **game**.
Here however the gate-endpoint must be specified.
Repack and Re-Sign the APK and install it on your Phone/Emulator.

Then to the server side:

1. Clone the repository recursively: `git clone --recursive https://github.com/Yothri/Flarine.git` 
2. Open up **Flarine.sln** in Visual Studio and hit **Build → Build Solution**.
3. Start all three servers in the following order from the `Build/Debug/net461` directory: 
    * Flarine.Gate.exe
    * Flarine.Login.exe
    * Flarine.Game.exe

If they are running type `exit` to all servers to generate a configuration in `Data/Config/` folder.
Login and Game Server might crash on first start if you dont have a database server running with default credentials. There should be a file in `Config` folder called `MySqlConfiguration.json` where you are supposed to put your MySql credentials. Simply restart Login and Game Server and they should not crash anymore. Now if everything worked well, Flarine has created database tables in your database.

More to come later.