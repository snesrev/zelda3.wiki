# macOS

### create an .app for zelda3 after compiling instead of through the terminal  

Step 1: Download [this](https://cdn.discordapp.com/attachments/1023349627690422342/1030919955664875582/zelda3.command) `.command` file and place it somewhere that you won't move it, I chose the Applications folder since that's where I'm putting the app itself as well (the app will stop working if you move the command file). [Alternatively you can make it yourself if you want in textedit since it's just 2 lines of code]  
    
     cd zelda3  
     ./zelda3

Step 2: Launch Automator and create a new application  
<img width="500" alt="Step2 copy" src="https://user-images.githubusercontent.com/114783946/196009988-efc02e57-cb62-4aab-979f-354100f7adb7.png">

Step 3: Drag the zelda3.command file into the box, then type open into the search box and drag "Open Finder Items" into the box.  
![Step3](https://user-images.githubusercontent.com/114783946/196010084-e94da43a-1ffa-456a-a782-86aa99d4cffc.png)

Step 4: On the "Open Finder Items" section, select the "Open with" dropdown and choose "Other...", then scroll down to Utilities and select Terminal.  
![Step4 copy](https://user-images.githubusercontent.com/114783946/196010262-8089ec01-a9a6-4d39-b15a-957d01fa45e1.png)

Step 5: Go to File, Save or Press Command+S and save the app wherever you want, I chose Applications. Make sure the File Format is an Application.  
![Step5 copy](https://user-images.githubusercontent.com/114783946/196010332-ab83466e-3e8e-4c09-acae-7ae26aef13e7.png)

Step 6: The app will be saved but it will have the generic Automator Icon. To change it to whatever you want, right click on the app and choose "Get Info". Then, convert any image to an ICNS file and drag it on top of the Automator Icon to change it. Congrats, you're done and now have a .app file to run zelda3 with instead of manually having to use Terminal!  
![Step6 copy](https://user-images.githubusercontent.com/114783946/196010454-60a866b2-6f64-4e50-9086-902778e9036f.png)  
[Switch Port Icon](https://cdn.discordapp.com/attachments/1023349627690422342/1030922761822023700/zelda3.icns) (Credit to KiritoDV)  
[Server Icon](https://cdn.discordapp.com/attachments/1023349627690422342/1030922762144981052/Server_Icon.icns) (Credit to Goodly)  
Instructions Provided by Marshtomp









