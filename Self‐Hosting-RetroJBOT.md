# Self-Hosting RetroJBOT


> [!IMPORTANT]
> This page is under construction


So you wanna self-host RetroJBOT, huh?

Well here is what you got to know before self-hosting the bot.

- Please don't claim the bot as "your own"
- Follow the license. This means you can't make your fork proprietary (not open-source)
- This also means you can't change/remove the license because it is irreversible.
- Don't use the name "RetroJBOT" and/or the profile pic in your bot.
- Put the original link for the bot.

With all that being said, let's begin.

First you'll need to install node.js, Visual Studio Code (or really, any code editing software), and git, (and/or GitHub Desktop, if you prefer GUI's...)

If you don't have any of these packages installed, You can download them here:

Node.js: https://nodejs.org/en

Visual Studio Code: https://code.visualstudio.com/

git: https://git-scm.com/

GitHub Desktop: https://github.com/apps/desktop

With that all being said, Let's begin.


# (1) New Beginnings
Step 1. Ensure that you are connected to the internet, Login to discord, and click on "New Application"

![image](https://github.com/user-attachments/assets/589e7821-e107-4f85-8b8a-5605e5392cb7)

Step 2. Name it whatever you want and then agree to Discords TOS and stuff, then Click on Create.

![image](https://github.com/user-attachments/assets/91f132ef-165e-4d69-9922-130821a44e99)

Step 3. Edit your bots description, name, etc. Once you done that, Click on Bot.

![image](https://github.com/user-attachments/assets/f1dc4507-e9f9-494c-a6f1-bf13931773d4)

Step 4. If you want your bot to be private, Turn off the switch here. Otherwise leave it alone. Once you do that, Click on Reset Token.
![image](https://github.com/user-attachments/assets/56719b2b-6732-4a2b-ae85-6628705c64e6)

Step 5. It'll ask you if you want to reset the bots token. Click "Yes, Do it!"

![image](https://github.com/user-attachments/assets/163d02c8-eb91-4e86-ad0d-3b7947595268)

Step 6. Should you have Multi-Factor Authentication, It will ask you for your 6 digit authentication code. Skip this step if you don't have Multi-Factor Authentication, or 2 Factor Authentication. 

Step 7. It will then give you a string of random characters. This is the bots token. Copy it and save it somewhere private for now. Don't share it with anyone else. 

![image](https://github.com/user-attachments/assets/11883021-1793-4663-9661-38077244350f)

# (2) Setting up the bot.
Step 8. 

Click Fork on the main page 

![image](https://github.com/user-attachments/assets/fdedfc41-847d-4204-8f31-41a1c4a857e3)

and Write the name, and description, click Create Fork.

![image](https://github.com/user-attachments/assets/39974c55-cccb-4a8f-8ce2-b25fac1b0f38)

OR

Open Powershell, Command Prompt or Terminal and type in the following commands:

`git clone https://github.com/GlitchyZorua/RetroJBOT-TS.git`

This will download the source code for the bot.

If you are using GitHub Desktop...

Click on "File" > "Clone Repository" or Hold CTRL + SHIFT + O

![image](https://github.com/user-attachments/assets/559c64f1-5f38-44b0-92b0-fc3d658439eb)

Then on the top click on "URL" then in the URL Repository box, type in "GlitchyZorua/RetroJBOT-TS"

![image](https://github.com/user-attachments/assets/cf1143fd-0076-49d3-acaf-4fd75b76de6b)

Then click "Clone"

Step 9. Find the Repo via File Explorer or whatever your file manager is called, then Right Click, and then create a new file. Leave the file empty, but change the file type from `.txt` to `.env`

![image](https://github.com/user-attachments/assets/5cec3c50-636b-4f3a-944c-6a260b5efa0e)

Step 10. Open it with Visual Studio Code or whatever you use to view code, type in "`TOKEN=`", then (without any spaces), paste in your token and save.

Step 11. Create another file, name it "`.gitignore`"

Step 12. Paste in the following strings:

```

.env 
\node_modules
.vscode/
\production

```

This will tell GitHub to not to Upload these files to the Repository.

### The GUI way of starting up.
Step 13. Finally, Open start.bat. If you are on linux, open start.sh

> [!DANGER]
> Do not attempt to run start.bat under wine. It will break things. Don't be dumb.

Step 14. A nice GUI interface should appear. 

From here, you wanna click on First-time Start-Up.

![image](https://github.com/user-attachments/assets/a6195d42-4efb-49c9-9ee3-bc7875e3f182)

Step 15. When it's done, click on "Menu", then click on "Start RetroJBOT"

![image](https://github.com/user-attachments/assets/5bc82760-a424-49e9-961c-5890c94ee74d)

Step 16. Pick how you want retrojbot to be run.

Loop mode will restart the bot when it crashes.
You can hold CTRL + C to stop the the process if you need it to.

Halt when Crash will stop the bot when it crashes

Step 17. Ta-da! Enjoy your self-hosted bot. 

![image](https://github.com/user-attachments/assets/f7bf200a-9fc5-43c1-8cd1-9683d0734bd8)


> [!TIP]
> You can also run "Quick Load.bat" to quickly run the bot without having to click around in the GUI.


### The terminal way.

Step 18. Type in the following commands in your terminal or whatever:


Build NPM:

`call npm install`

`call npm run build`

Run Node:

> [!TIP]
> Quick Load will also work in the terminal too.


`call npm ci`

`call npm run build`

`call npm run start`

