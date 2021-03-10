**Note: Be sure that you have all [prerequisites](https://github.com/Shirodork/The-Derp-Bot-3/wiki/Prerequisite-Installations) installed before continuing!**

***
## Cloning the Repository
### Github Desktop
* If you are using Github Desktop, clone the repository from the main page to an easily accessible location on the hosting device. 

### Git Application
If you are using Git, you can clone the repository via the following command:

`git clone https://github.com/Shirodork/The-Derp-Bot-3.git`

## Installing the Dependencies
Using the terminal or CMD, access the directory that the bot is stored in. In order the install dependencies, you will need to run the following commands within the bot's directory:

`npm install`

You should see that all dependencies are installed. 
***
## Creating your own Config
Provided with the bot is an example config. This example config tells you exactly everything that you need to run all code in the bot. Once you are done editing the config, rename the config.example.js to config.js! **Please note that you will need to set up accounts and obtain API keys for the following APIs:**

#### APIs
* [Discord Developer Portal]()
    * You will need a Client ID and the Secret Token
* [Twitch Dev API Key](https://dev.twitch.tv/console/apps)
* [KSoft API Key*](https://api.ksoft.si/)
* [Steam API Key](https://developer.spotify.com/documentation/web-api/)
* [Spotify Key](https://developer.spotify.com/documentation/web-api/)
    * You will need a Spotify ID and the Spotify Secret API Key
* [Genius API Key](https://genius.com/developers)
* [Amethyste Key](https://amethyste.moe/en)

#### Disabled Commands/Plugins
You can enter the filenames of any commands or plugins you wish to be disabled. This is an array. **These can be left blank**

#### DiscordBot Lists
If you have your bot hosted on one of these websites, the API key will allow bot stats to be communicated. **These can be left blank**

#### Bot Dashboard URL
The bot supports dashboard integration. However, the current iteration is being upgraded. The bot will not work without a website. If you have a GitHub open for your bot, enter it in the website URL. If not, please enter a default URL to a default site such as https://www.google.com/

#### Support Server
If you plan on creating a support server, you can populate information regarding your server here. Currently, it defaults to my support server. **Recommend you change this**

#### Default Settings
The bot allows certain commands to be run in DM channels. These are the settings for that. 

#### Custom Emojis
Custom emojis that the code references. Can be changed to anything you may want. 

#### Mongo Database
The bot requires a MongoDB database to function. This database holds information and custom configuration for every guild it is in. It also holds command data as well as relevant user data. **This is REQUIRED. Please see the MongoDB section for a quick start guide.** 
***
## MongoDB Quickstart Guide
You must have an account set up with [MongoDB](https://www.mongodb.com/)

Once logged in, you will need to create a new Cluster. Choose a provider and a region that is closest to where you bot is being hosted. 

A cluster should now be created. Click on the "Connect" button within the cluster to bring up a connection guide.
Simply click on the green button that says “Add Your Current IP Address”. From there, create a user to link to the cluster. **Make sure to remember your credentials for the user because they will be used for further steps.** Once you complete that, move on to your connection method.

For this tutorial, we will be using MongoDB Compass which is MongoDB’s GUI that allows for easy access to clusters and a good way to have analytics on your data. If you do not have MongoDB Compass, follow the instructions it provides for downloading the program. 

The URL that you are given is what you will copy and paste into your MongoDB Compass portal. In the URL, you will see that a part of it has “<password>”. You will replace this with the password for your cluster user account. Once you paste this link into your MongoDB Compass portal, you will see your cluster!

**Note: These instructions have been pulled from [this tutorial.](https://towardsdatascience.com/creating-a-discord-bot-from-scratch-and-connecting-to-mongodb-828ad1c7c22e) Be sure to check out the MongoDB section for screenshots and further instructions. **

**Be sure to add this URL to the config MongoDB section!!!**