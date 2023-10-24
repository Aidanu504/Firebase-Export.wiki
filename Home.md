### Introduction
This application is a Node.js based server that facilitates the extraction and export of data from a Firebase Realtime Database to CSV and JSON files. This was designed to simplify the process of extracting this data. Providing a user friendly interface to enter the Firebase Database URL and path to the Firebase Admin SDK JSON file. It was created to handle data export from the project [Hidden_Village_V0.4](https://github.com/JThoe26/hidden_village_v0.4) (data export from other Firebase projects would not be handled properly by this program).
### Main repository
- https://github.com/JThoe26/hidden_village_v0.4
### Step-by-Step guide
- [Running the application](https://github.com/Aidanu504/Firebase-Export/wiki/Running-the-application)
### Application flowchart
Below is a flowchart of this application. The time complexity is O(n) where n is the size of the data.
```
[Start]
 |
 v
[Express.js Server Initialization]
 |
 v
[Listening on Port 3000]
 |
 v
[Handling GET Request for "/"]
 |
 v
[Respond with HTML Form (index.html)]
 |
 v
[Handling POST Request to "/export"]
 |
 v
[Extract firebaseUrl and adminSdkPath from Form Data]
 |
 v
[If firebaseUrl or adminSdkPath is Missing]
 |   |
 |   v
 |   [Respond with 400 Bad Request]
 |
 v
[If Both firebaseUrl and adminSdkPath Provided]
 |   |
 |   v
 |   [Call exportData Function from exportModule]
 |   |
 |   v
 |   [Initialize Firebase]
 |   |
 |   v
 |   [Fetch Data from Firebase Realtime Database]
 |   |
 |   v
 |   [Calculate Maximum Landmark Counts]
 |   |
 |   v
 |   [Generate CSV Headers]
 |   |
 |   v
 |   [Format Data]
 |   |
 |   v
 |   [Write JSON Data to File]
 |   |
 |   v
 |   [Create CSV Writer]
 |   |
 |   v
 |   [Write Data to CSV File]
 |   |
 |   v
 |   [If Export Successful]
 |   |   |
 |   |   v
 |   |   [Respond with "Data exported to CSV and JSON"]
 |   |
 |   v
 |   [If Export Error]
 |       |
 |       v
 |       [Log Error]
 |       |
 |       v
 |       [Respond with 500 Internal Server Error]
 |
 v
[Exiting the Process]
 |
 v
[End]
```
