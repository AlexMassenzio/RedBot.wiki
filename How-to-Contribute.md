#So you want to help RedBot take over the world, eh?

##Well here are the tools you will need in order to assist in its righteous conquest:
* [Visual Studio 2015 Community](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)
* A basic understanding of C#
* Knowledge of how to use Git and the [Git Flow](http://nvie.com/posts/a-successful-git-branching-model/) pipeline.

###It would also be helpful to know these as well, but it is not necessary:
* A basic understanding of SQL
* Asynchronous programming in C#

-------

##Now, with that out of the way, lets get to business!

###1) Getting Set Up With Git/Github
After you [fork](https://guides.github.com/activities/forking/) RedBot, you will want to clone the dev branch to your local machine. Make sure to have all of your pull requests to go into dev!

###2) Contributing Code
This bot runs off of [Discord.Net](https://github.com/RogueException/Discord.Net), an unofficial .Net wrapper for the Discord API. The wrapper might seem a little daunting at first, but I got most of the stuff you shouldn't have to worry about out of the way already.

For most of the commands you make, you should only need to change [RedBot/RedBot/RedBotClient.cs](https://github.com/AlexMassenzio/RedBot/blob/dev/RedBot/RedBotClient.cs). Within the file, you should see a function named:

    private void ProcessMessage(object s, MessageEventArgs e)

This is where you add new commands to. *MessageEventArgs e* contains all available info about the message sent, including the channel, the sender's information, and all of the permissions pertaining to them. I've already added a couple of commands to get you familiarized with the layout. If you want to make a text-game or something that will require a lot of code, I'd recommend making your own class, and send in *e* to the class to get the info about each message sent. Once you finish your command, I'd recommend messaging me to add it to RedBot's [List of Commands](https://github.com/AlexMassenzio/RedBot/wiki/List-of-Commands).

Here is the [documentation](http://rtd.discord.foxbot.me/en/legacy/) for Discord.Net. Also, here is a [list of commands](https://github.com/Kwoth/NadekoBot/blob/master/commandlist.md) the popular NadekoBot uses if you need inspiration!