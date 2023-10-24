# Step-by-step guide for running this application 
### Step 1
Open https://firebase.google.com/ and select "Go to console" from the menu at the top right corner of the page. You will be prompted to log into your Google account.
![FB1](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/37127090-b5a3-4c96-9058-5176e2471bc1)

### Step 2
Once inside of the console select your firebase project.
![Screenshot 2023-10-11 161444](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/f2609bd1-2d36-45b1-94c9-521140a731b6)

### Step 3
Once inside of your project select the setting icon on the lefthand side of the screen 
![Screenshot 2023-10-11 161658](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/6f8a0afe-384a-4b78-be71-4ad5749c4223)

### Step 4
After selecting the setting icon select "project settings"
![Screenshot 2023-10-11 161808](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/f2a5863e-698e-4022-873a-e8b93c838bed)

### Step 5 
Inside of project settings select the "service accounts" tab. 
![Screenshot 2023-10-11 161932](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/0250c1d2-b6e5-4157-a677-4b2b3ec56730)

### Step 6
Inside of service accounts scroll down and select the "Generate new private key" button. 
![Screenshot 2023-10-11 162205](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/668cba64-0af4-4f17-b6fd-00fbbe8c2be3)

### Step 7
Once the pop up below appears, select the "generate key" button. 
![Screenshot 2023-10-11 162326](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/7e708bb9-4460-4af0-837d-b14a4c508409)

### Step 8
Once you have cloned and opened the repository in VS Code open the terminal and run the command.
```
npm install
```
![export1](https://github.com/Aidanu504/Firebase-Export/assets/112585010/cfaecdae-19d2-4799-ad32-24197096961c)

### Step 9
After running that command run the command below to start the application.
```
node app.js
```
![export2](https://github.com/Aidanu504/Firebase-Export/assets/112585010/cf9e5fd2-aaa7-4fd4-9a87-070504288c4e)

### Step 10
If you see the log in the image below you know the application is running properly. If this is the case you can navigate to http://localhost:3000/
![export3](https://github.com/Aidanu504/Firebase-Export/assets/112585010/a314f976-2a3c-48d2-9d08-dfec0300ef42)

### Step 11
Once opened the web page should appear as seen below.
![export4](https://github.com/Aidanu504/Firebase-Export/assets/112585010/c321ebbe-64fb-4179-b9af-ce03f72a319b)

### Step 12 
The first thing you need to enter is the Database URl. To find this reopen firebase on your web browser. You will have to return to the project settings "service accounts" page. If you have forgotten how to do this,  go through steps 1 through 5 again. You must copy the databaseURL inside of service accounts (be careful to copy just the url and not the quotation marks when copying).
![Screenshot 2023-10-11 164841](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/8e89d125-3e1e-4d86-9c4f-da31557ab8e4)

### Step 13
Once you have copied this URl return to http://localhost:3000/ and paste it into the "Firebase Database URL" box as seen below.
![export5](https://github.com/Aidanu504/Firebase-Export/assets/112585010/11d09e5c-23a9-488e-a28a-caf948a0ad01)

### Step 14
After this has been pasted you will need to copy the path of your Firebase Admin SDK. To do this you must locate the location where it is stored. It will show up under the downloads tab in file explorer if you are using Windows. Once you've located the JSON file, right-click it and choose "copy as path" from the menu that appears. If you are on mac you can follow this tutorial to copy file path https://setapp.com/how-to/how-to-find-the-path-of-a-file-in-mac#:~:text=While%20holding%20down%20the%20Control,file%20path%20name%5D%20as%20Pathname.
![Screenshot (1)](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/3f7e07bf-d867-47b9-b702-dae60ebec105)

### Step 15
Once you have copied this path return to http://localhost:3000/ and paste it into the "Path to Firebase Admin SDK" box as seen below. 
![export6](https://github.com/Aidanu504/Firebase-Export/assets/112585010/ff5d53ea-ef10-4008-a38f-f73a765a87f7)

### Step 16
Once these are both select the "Export Data" button. 
![export7](https://github.com/Aidanu504/Firebase-Export/assets/112585010/eb4b89db-e9d2-48dd-b5ec-89b4318689ac)

### Step 17
If data has been exported correctly the message highlighted below will appear on screen. 
![export 8](https://github.com/Aidanu504/Firebase-Export/assets/112585010/b58e6da5-40c2-4013-b778-cd26a480b285)
