Welcome to the ShinobuBot wiki!

#ShinobuBase
|Command       |Arguments|
|-------|---------|
|.commands|Lists the modules loaded.  `.commands module_name` can be used to list the commands specific to a module|
|.modules|Lists the loaded modules
|.modules available|Lists all the modules that can be loaded|
|.load module_name|Loads/reloads the specific module|
|.load *| Loads all unloaded modules|
|.reload| Reloads Shinobu's config file and reloads all the startup modules|
|.unload module_name| Unloads the specific module|



#ShinobuCommands
|Command       |Arguments|
|-------|---------|
|.echo message| immediately sends anything after the .echo command to the same channel|
|.broadcast message|Sends the message to the default channel of all the servers Shinobu is connected to.|
|.tell channel_name message|Posts the following message to a channel that the user typically doesn't have access to.  Use .channels to see available channels on the server.|
|.channels|Lists all the available channels on the server.  Even lists ones the user cannot see.|
|.who|Gets "instance name" from Shinobu's config and prints it to the channel.|


#AudioPlayer
|Command       |Arguments|
|-------|---------|
|.yt url|Adds the youtube video to the music queue.  Joins the voice channel the sender is in and plays the song if it is the first in the queue.|
|.list|lists the current queue of audio|
|.pause| Pauses/Unpauses the currently played audio|
|.next|Advances to the next song in the queue.  Shinobu will stop playing music if there are no more songs in the queue|


#RegexResponse
|Command       |Arguments|
|-------|---------|
|.learn regexp\|response|Tells Shinobu to learn that every time the regexp pattern is matched, to respond with `response`.  There are built in prefixes and suffixes to make certain patterns easier.  For example, `.learn hi|how are you?` will never respond to `high score` or something like that.  The `hi` must be in a message of its own, or a word of its own.  It will respond to `hi there`.  The `regexp` argument will take any regular expression.  There are, however, built in safeguards against simple expressions such as `[a-z]+`, Shinobu will not learn these.  Multiple varying responses can be added by multiple learn commands.  `.learn hi|hey` followed by `.learn hi|hello` will cause Shinobu to alternate between hello and hey randomly whenever she sees `hi`.|
|.unlearn reqexp|Will tell Shinobu to forget the regular expression provided.|
|.relookup message| Will give the first learned pattern that matches the message and its responses.|
|.block regexp| Will tell Shinobu to never learn the given regular expression.|
