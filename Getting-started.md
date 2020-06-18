# Installation

## Step 1: Download dependencies  

Before run the application you need to download the latest files from their repositories.  

There are two steps to follow, first download the server-side classes required by Foxy using composer.  
Run `composer install`  

Then download all the client-side files like javascript and css using bower.   
Run `bower install`  

## Step 2: Deployment

Deploy all your files to your server.

## Step 3: Settings  

Open the configuration file (located in /classes/config.php) and fill it at your needs, the first parameter 'sitename' is your server url or ip, if Foxy runs inside a folder include the folder name here, for example https://myserver.com/foxy  

Other mandatory parameters are the related to the database connection, the rest have a default values or not break the application if empty.

