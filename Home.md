# Welcome to the medialist Wiki!
This wiki is to introduce people to the medialist project, it should give them an understanding of why this project was created, what this project does and how the project is structured.

## Why did I create this project
Even though there are already existing solutions, is because those solutions tended be very geared towards a certain type of media like books or a different one for games. Also, they are not very customisable so if you wanted to add another image, note, or name to the media then you were not able to. This project is supposed to give a user more options to be able to personalise their media list in the way that they would like.

## What does this project do
At the time of writing this project allows you to create, read, update, and delete media listings. It stores the media, media types, and genres in separate repositories on a local MongoDB database.

## How is the project structured
At the time of writing there are 3 projects, each with their responsibilities for handling the web applications.

### MediaList.Data project
The data project is used to interact with the MongoDB database directly and seed the data in the event that the database does not exist or is not populated.

You can access the local MongoDB database by using MongoDB Compass.

### MediaList.Services project
The services project is supposed to act as a middle man between the web interface and data projects. This allows for the web interface to access and modify the data in multiple places while being able to change how in one place. 

### MedialList.WebUI
The webui project is used to give the user access and allow them to manage their media's.