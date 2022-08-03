# Welcome to Ranger Installation Wiki!

This guide will take you through the steps to install & run this bot. This guide assumes that you have already have NodeJS installed.

# Download the repo

|Preferably you should run your discord bot on a system that can stay on 24/7. A raspberry pi 4 should be efficient. It is recommended to run the bot on a Linux server.|  |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
|                                                                                                                                                                       |  |
First use your preferred package manager to install [git](https://git-scm.com/)
Now type the following command into folder where you wan to store the bot files.

    git clone https://github.com/aaronplayz-sys/ranger
If you want the Bare Bones version do 
`git clone https://github.com/aaronplayz-sys/ranger/tree/Bare-Bones`

## Install the packages

Once you have cloned the repository go ahead and go into that folder.
Depending on the system your using the steps to take can be different but the command is still the same.

All of the packages that are need are already listed in the package.json & package-lock.json files all you need to type is 
`npm install` and all of the dependencies will then be installed.

However, since this bot uses Typescript we need ts-node which has to be installed as a global package: 
`npm install -g ts-node`

## Configuration

At this point your **almost ready** to go! But some configuration is **needed**!

Environment Variables (aka ENV's) were used in this repo. Since any file with a . (dot) in front of a file name makes the file hidden I decided to make it a text file. Simply rename the file ".env". Now using your favorite code editor open the .env file and input your credentials.

    TOKEN="YOUR DISCORD BOT TOKEN"
Replace "YOUR DISCORD BOT TOKEN" with your actual bot's token

    MONGO="YOUR MONGODB URI
Again replace "YOUR MONGODB URI" with your mongodb URI.

## What's MongoDB?

MongoDB is a database host

### How to get a MongoDB URI

Simply go to [mongodb.com](https://mongodb.com) and sign up for a free Atlas account. After that create a shared cluster, shared clusters are free. Feel free to choose any location that are available to you.

Wait for the database to provision. While this happens you might be asked to set up network access, here your can put your public IP or the Public IP of your VPS. After the database finish provisioning click the "Connect" button
![enter image description here](https://cdn.discordapp.com/attachments/417837573256380426/980587654150254653/unknown.png)

A window will appear and give connection methods, click "Connect your application"
![enter image description here](https://cdn.discordapp.com/attachments/417837573256380426/980588487189360710/unknown.png)

Now you will a few options here, take a look at the image for diver and version selection. Your code will be different so that's why it is blurred.
![enter image description here](https://cdn.discordapp.com/attachments/417837573256380426/980589894621622292/unknown.png)

## Almost done configuring your bot!
Yes you are almost done! But not yet!

With your favorite text editor open the "index.ts" file and scroll until you see

    client.on('ready', () => {
    console.log('Bot is ready!')

    new WOKCommands(client, {
        commandDir: path.join(__dirname, 'commands'),
        typeScript: true,
        testServers: ['YOUR GUILD ID HERE'],
        botOwners: ['YOUR DISCORD USER ID HERE (ex. 123456789)'],
        mongoUri: process.env.MONGO
    })    
Replace what's needed with IDs. You may need to enable developer mode. In the discord app or browser go to settings and find the "Advanced" tab. Here you find Developer mode toggle, toggle it on.

Because this bot has slash commands capability, if you make commands global by default it can take up to 1 hour to sync, for testing purposes this is not ideal. To grab a server ID simply right click on the server's icon, you should see the option "Copy ID", click it, the servers ID is now copied to your clipboard. Now simply paste the ID between the `['']` space for the testServer line.

For botOwners the ID would be your ID. **NOT** name#1234. It would be a string of numbers similar the server ID. The easy way to get this is by going to a server, find your name, right click, click Copy ID. Now you have your ID. Now you can paste in the ID for the botOwners line.

Since the lines "testServers" and "botOwners" are an array you add multiple ID's, just make sure to add a comma (,) in between.
Example: `['123456789', '987654321']`

# Your bot is now ready!
Give yourself a pat on the back, you did it!
#### To start your bot do `ts-node .` or `ts-node index.ts`

##### Feel free contribute to this open source repository!
##### Kudos to [StackEdit](https://stackedit.io/) to make markdown editing easy!
