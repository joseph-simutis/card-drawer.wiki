# Card Drawer Wiki
## Installation
1. Go to whichever release you wish to install and download the zip file attached.
2. Unzip the contents of the file into an empty directory.
3. Use the command line to navigate into the directory that you put the files in.
4. Run the gradlew task installDist.

After that, you should be able to run Card Drawer by running the script in build/install/card-drawer/bin.
## Options
### --deck-file
This option is required in order to run Card Drawer. --deck-file sets the location that this program looks at to determine the contents of the deck. The way this file is to be structured is with each line being the name of a card. (The exceptions to this are tags, which will be explained in a later section.)
### --count
This option is optional, but if not provided it will be requested when you run the program. --count sets the number of cards to be drawn. If this number is higher than that of the cards that can be drawn from, then the program will crash with a NoSuchElementException.
### --delay
This option is optional and defaults to 0. If set to a positive number, this option will add a delay between drawing cards. This delay is measured in seconds. If set to a negative number, the program will crash with an IllegalArgumentException.
### --tag
This option is optional. You can use this option any number of times, and each will add a new filter. A filter is a string in the format of either "-TAGNAME" or "+TAGNAME". If you use the minus sign before the tag, then the filter will prevent drawing any cards with that tag. If you use the plus sign before the tag, then the filter will only allow drawing cards of that tag.
## Tags
Tags are a comparatively complex system that allow you to filter cards in a deck without needing multiple deck files. In the --tag section, the format of filters were covered. However, this system is not very useful if the cards don't have any tags. In order to give a card tags, you use a similar format, although you can put multiple in a single line with comma separation. Here's an example:
```
UNTAGGED_CARD
+TAG1
TAGGED_CARD
+TAG2,TAG3
TRIPLE_TAGGED_CARD
-TAG1,TAG3
SINGLE_TAGGED_CARD
```
If you try to remove a tag that was never added, then it will have no effect. As such, you will need to check to make sure you spelled all instances of tags in the deck file correctly. Also, the lines you put tags on cannot be drawn as cards, so there are only 4 draw-able cards in the previous example.