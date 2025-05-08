# Setting up the Server Plugin

## Downloading the plugin

You can download a stable release of the plugin on the [releases](../releases/) page,
or you can get a dev build at the [actions](../actions/) page.

Make sure to download the version that matches your version of SourceMod!

## Installing the plugin

> [!WARNING]
> **Make sure** you have installed and setup all the plugin requirements, listed on the [README](../../blob/master/README.md).

Inside the downloaded release there should be a folder structure that matches your sourcemod installation, e.g. "addons/sourcemod/". Simply extract the archive into your server installation such that it writes into that folder structure, replacing any previous installation of the plugin you may have.

## Configuring the plugin

There are two different parts to configuring the plugin. You'll need to edit the cvars to add the bot token, configure which channels the bot should relay, and so on.

Then there's the translation phrases, which are the way the actual relayed messages will look, and which server events you want to be relayed.

### CVar configuration

First, you'll need to run the server with the plugin installed.

If everything is working and setup correctly, it will generate a default configuration file at `<server_path>/cfg/sourcemod/yadr.cfg`.

The values there are all documented already, and should be self explanatory.

`TODO Show some examples of the channel id list and such cause they're a little confusing`

### Phrase configuration

First, you should check out the translation phrases that come packaged with the plugin. In the release archive, or in your server installation, check out the two yadr .txt files inside.

If you want to modify these files for your own server, I would highly recommend copying them to a new folder that matches your server's language, e.g. `addons/sourcemod/translations/en/yadr.info.phrases.txt`, or `addons/sourcemod/translations/ru/yadr.info.phrases.txt`.

If you don't do this, updating the plugin in the future will overwrite your changes, which will require you redo them!

***

- `addons/sourcemod/translations/yadr.info.phrases.txt`: This file contains phrases for relay-related things that the bot outputs.
Everything here provides a ton of relevant data that you can insert into the phrases for whatever you want.  
For example, you can have the bot spit out the server's IP Address, tags, etc whenever the map changes:  
`TODO EXAMPLE HERE`  
Or, you can show all important information for moderation purposes whenever a player chats:  
`TODO EXAMPLE HERE`

- `addons/sourcemod/translations/yadr.phrases.txt`: This is the typical translation file included in most plugins. If you are a typical user, you do not need to modify this file. Various unimportant phrases are taken from this file, feel free to translate these into other languages and make a pull request!