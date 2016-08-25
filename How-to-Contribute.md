#So you want to help RedBot take over the world, eh?

##Well here are the tools you will need in order to assist in its righteous conquest:
* [Visual Studio 2015 Community](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)
* A basic understanding of C#. (If you haven't used it but used C/C++, you'll be fine!)
* Knowledge of how to use Git.

###It would also be helpful to know these as well, but it is not necessary:
* A basic understanding of REST
* Understanding how to edit config files in Visual Studio.
* Asynchronous programming in C#

-------

##Now, with that out of the way, lets get to business!

###1) Getting Set Up With Git/Github
After you [fork](https://guides.github.com/activities/forking/) RedBot, you will want to clone the dev branch to your local machine. Make sure to have all of your pull requests to go into dev!

###2) Contributing Code
This bot runs off of [Discord.Net](https://github.com/RogueException/Discord.Net), an unofficial .Net wrapper for the Discord API. The wrapper might seem a little daunting at first, but I got most of the stuff you shouldn't have to worry about out of the way already.

Your starting point should be at [RedBot/RedBot/RedBotClient.cs](https://github.com/AlexMassenzio/RedBot/blob/dev/RedBot/RedBotClient.cs). Within the file, you should see a function named:

    private void InitializeCommands(CommandService cmd)

Within this function, you will see that all commands are put into categories such as *UtilityCommands* or *ChallongeCommands*. Pick which category best fits the feature you want to add, and add the command to the corresponding file. The format for adding commands can be found in Discord.Net's [commands documentation](http://rtd.discord.foxbot.me/en/legacy/features/commands.html). You can find more in-depth examples there, but for now let's go trough a simple example:

    cmd.CreateCommand("ping") //create the ~ping command. note the lack of semicolon
		.Description("Replies with \"pong!\".") //adds a description. can be accessed with ~help ping
		.Do(async e => //runs the code for the given command
		{
			await e.Channel.SendMessage("pong!"); //look below for an explanation.
		});

The **e** variable contains all the info about the player, the channel they are in, and other useful info. If you don't understand what asynchronous programming is, then just know that **await** should be put before *e.Channel.SendMessage*.

If you want to make a text-game or something that will require a lot of code, I'd recommend making your own class, and send in *cmd* to the class to make sure you can create commands there. Once you finish your command, I'd recommend messaging me to add it to RedBot's [List of Commands](https://github.com/AlexMassenzio/RedBot/wiki/List-of-Commands)!

**Here is the [documentation](http://rtd.discord.foxbot.me/en/legacy/) for Discord.Net. Also, here is a [list of commands](https://github.com/Kwoth/NadekoBot/blob/master/commandlist.md) the popular *NadekoBot* uses if you need inspiration!**