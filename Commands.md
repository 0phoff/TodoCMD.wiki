![TodoCMD](https://rawgit.com/0phoff/TodoCMD/master/assets/logo.svg)

  The Commands

---

This page will explain all the different commands and their flags.
You can always add the -h (--help) flag to a certain command in the application to get a brief summary of how it works!

This CLI has a few settings, which are stored in a directory. The directory and the config.json settings will be created the first time you run the application.
  - Linux   : HOME/.config/todocmd
  - Mac     : HOME/Library/Preferences/todocmd
  - Windows : APPDATA/todocmd

## Global flags
Before we start explaining all the commands, we will list all the global flags that can be used with any of the commands.

_-f, --file <filename>_  
This flag is used to pass the file that the application will parse. If this flag is omitted, it will search for the _defaultFileName_ in the settings file and use that as a filename.

_-g, --global_  
This flag is used to tell the application that it needs to look inside of the global directory (where the settings are stored), instead of in the present working directory. This allows the user to have globally accessible TODO files.

_-h, --help_  
This flag is used to get a brief summary of a certain command and a list of all the possible flags for that command.


## Commands
Here follows a list of all the commands this application offers.

__todo__  
~~This command will open the TUI~~ (Not yet done, planned for V3.0.0)

__todo new [filename]__  
This command will create a new TODO file. You will be prompted to give a title and a description for your project. If no filename is given (either with -f or just after the command), it will use the _defaultFileName_ from the settings.

__todo list [regexp]__  
_todo ls_  
This command will behave differently depending on wether you give it an argument or not.  
If you do not give an argument, this command will simply print out all the lists that are in the TODO file.  
If you give it an argument, it will use it as a regular expression and try to match it against the titles and descriptions of the lists. It will then print out all the lists that match, together with their items.  

_-l, --limit_  
Used with the regexp mode. This flag will cause the regular expression to only be evaluated against the titles, and not against the descriptions of the lists.

_-i, --interactive_  
When using this flag, the user will be presented with a listing of all the lists in the TODO file. The user can then select a list and the application will display it together with all its items.

_-v, --checked_  
Used with regex mode. When this flag is used, only the checked items will be displayed.

_-x, --unchecked_  
Used with regex mode. When this flag is used, only the unchecked items will be displayed.

__todo list add [title]__  
_todo ls add_  
This command will add a list to the TODO file. The user will be prompted to give an input and a description for the list. If a title was given through the command line, it will be suggested as a title to the user.

_-n, --number_  
This flag is used to indicate where the new list should be inserted in the file. This index starts counting at 1.

__todo list rm [regexp]__  
_todo ls rm_  
This command will remove a list from the TODO file.  
If the user provided an argument, it will be used as a regular expression to match against the titles and descriptions of the lists. If there are multiple matches, the user will be presented with a listing and will then have to pick the lists to remove.  
If the user does not provide an argument, he will simply be provided with a listing of all the lists and will have to pick the lists to remove.

_-l, --limit_  
Used with the regexp mode. This flag will cause the regular expression to only be evaluated against the titles, and not against the descriptions of the lists.

_-a, --all_  
Used with regexp mode. This flag will cause all the matched lists to be automatically deleted.

__todo add [item]__  
This command will add an item to a list. The user will be able to pick the list from a listing.  
If no argument was provided, the user will be prompted to enter a text for the item.

_-l, --list <regexp>_  
This flag is used to indicate to which list the item needs to be added. It will only match the regular expression against the titles of the lists.

_-L, --List <regexp>_  
This flag is used to indicate to which list the item needs to be added. It will match the regular expression against the titles and descriptions of the lists.

_-n, --number_  
This flag is used to indicate where the new item should be inserted in the list. This index starts counting at 1.

__todo rm [regexp]__  
This command will remove an item from a list. If the regular expression matches multiple items, or if no arguments are given, the user will be given a listing to pick what items to remove.

_-l, --list <regexp>_  
This flag is used to indicate from which list the item needs to be removed. It will only match the regular expression against the titles of the lists.

_-L, --List <regexp>_  
This flag is used to indicate from which list the item needs to be removed. It will match the regular expression against the titles and descriptions of the lists.

_-a, --all_  
When this flag is used, all matched items will be removed, without asking the user to choose.

__todo check [regexp]__  
_todo v_  
This command will mark an item as being done. It will use the arguments as a regular expression to match against all the items. The user will then be given a listing of all the matched items and will be able to pick the one to check.

_-l, --list <regexp>_  
This flag is used to indicate from what list the application needs to search for items. It will only match the regular expression against the titles of the lists.

_-L, --List <regexp>_  
This flag is used to indicate from what list the application needs to search for items. It will match the regular expression against the titles and descriptions of the lists.

_-a, --all_
This flag is used to mark all the matched items as being done.

__todo uncheck [regexp]__  
_todo x_  
This command will mark an item as not being done. It will use the arguments as a regular expression to match against all the items. The user will then be given a listing of all the matched items and will be able to pick the one to uncheck.

_-l, --list <regexp>_  
This flag is used to indicate from what list the application needs to search for items. It will only match the regular expression against the titles of the lists.

_-L, --List <regexp>_  
This flag is used to indicate from what list the application needs to search for items. It will match the regular expression against the titles and descriptions of the lists.

_-a, --all_
This flag is used to mark all the matched items as not being done.


## Settings
Here follows a quick summary of all the settings inside of the config.json file.
  - defaultFileName _("TODO.md")_ : This is the filename that will be used if none is given.
  - maxListSize _(50)_ : When the user is prompted with a listing, this setting regulates how many lines the list can take. If there are more items than lines, the list will scroll.
  - strikethrough _(true)_ : Some terminal cannot display strikethrough text. Setting this to false will replace strikethrough text with underlined text.


## Tips & Tricks
To end this page, we will share some tips and tricks that we commonly use.
  - __Beware of special characters in your regular expressions!__  
    special characters like ( ) / \ | # need to be escaped. Another option is to quote your entire regular expression.
  - __Beware of spaces in a regular expression!__  
    Spaces in your regular expressions cause the application to treat them as seperate arguments. These arguments will be combined with the following regexp code _(.|\n)+_ which basically means any character one or multiple times. While this will usually reflect in the correct behaviour, it might sometimes give unwanted results. If you want a real space in your expression, escape it or put your entire expression inside of quotes.
  - __todo ls .__  
    This command will show all the lists with their items. Pretty handy for an overview of your project!
  - __filename__  
    If the application cannot find the filename you specified, it will try to search for a few variants of that name:
    * filename
    * filename.md
    * .filename
    * .filename.md
  - __Auto global file__  
    If the file cannot be found in the current working directory, the application will automatically search for a global file with the same name.