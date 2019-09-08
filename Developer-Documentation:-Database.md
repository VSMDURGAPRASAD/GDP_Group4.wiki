### Developer Documentation: Database

#### Installation instructions:
- We used MongoDB for our project database.
- The installation of MongoDB locally are as follows:           
- Google MongoDB it will display the following page --->https://www.google.com/search?q=mongodb&rlz=1C1GCEB_enUS827US827&oq=mongodb&aqs=chrome..69i57j0l4j69i61.2960j0j7&sourceid=chrome&ie=UTF-8. 
- Select the first link.
- It will redirect you to  --->https://www.mongodb.com/
- On the top right you will find Try Free click it.
- Now you will find three options cloud, server, and tools.
- Select server option and you will find version, OS, and package select the appropriate options.
- Skip this process using this link.  --->https://fastdl.mongodb.org/win32/mongodb-win32-x86_64-2012plus-4.2.0-signed.msi.
- Follow this tutorial on how to install MongoDB.  --->https://www.youtube.com/watch?v=FwMwO8pXfq0
- After installation with a complete and single server, we have two folders created in our local C:\Program Files.
- Open the path C:\Program Files\MongoDB\Server\4.2\bin.
- Check for mongo.exe and mongod.exe for confirmation of successful installation.              

![Screenshots](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Misc/Screenshot%20(115).png)
- Now to start the MongoDB just open command prompt and change directory to "C:\Program Files\MongoDB\Server\4.2\bin" and type mongod and enter to start the database.
- We have an error while running the MongoDB for the first time.

![Sreenshots](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Misc/Screenshot%20(117).png)
- Create a C:\data\db to resolve this error.
- In command prompt type cd C:\ and md data\db to create this folder.

![Screenshots](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Misc/Screenshot%20(118).png)
- Now run the mongod command which will give no error.
- Now open another command prompt and go to the "C:\Program Files\MongoDB\Server\4.2\bin" and execute mongo.
-  This will open the mongo shell.
-  Now your database setup is ready for all CURD operations.

![Screenshots](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Misc/Screenshot%20(122).png)


#### Configuration instructions:

- For local MongoDB setup, goto the database.js file in the config folder and give your database name as "mongodb://localhost/GDP-4". Now your database is ready and can be checked in mongo shell.

![Screenshots](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Misc/Screenshot%20(123).png)

![Screenshots](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Misc/Screenshot%20(124).png)

#### Seed Data Loading:

- In models write a schema.
- In data create json file.
- Now connect the json file and schema in database.js.

![Screenshots](https://github.com/VSMDURGAPRASAD/GDP_Group4/blob/master/Misc/Screenshot%20(125).png)


