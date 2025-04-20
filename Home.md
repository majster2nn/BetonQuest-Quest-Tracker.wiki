This wiki provides info about BetonQuest Quest Tracker addon which is a still indev plugin addition to free BetonQuest plugin.

# Features:
-quest menu for displaying quest status (/questmenu) <br>
-adjustable quest statuses (locked/active/finished) <br>
-quest status placeholder for tracking if the quest was finished or not <br>

# Plans:
-sorting and filtering system for quest menu <br>
-more functions to quests such as multi-objective goals and description display <br>
-few more interesting features <br>

# Usage
## Currently there are 3 custom events, 1 placeholder and 1 tag that can and should be used.<br>
<br>
1. Download this template: [trackedQuest](https://github.com/user-attachments/files/19812082/trackedQuest.zip) - it is required by code to recognize your quest package as trackable.<br>
2. Unzip the file and place it inside of QuestTemplates folder **!!!WITHOUT RENAMING IT, LEAVE IT AS trackedQuest!!!**<br>
3. In package that you want to be trackable with description etc. add this line in package.yml under used templates:<br>

```yml
package:
  templates:
    - trackedQuest
```

## It should be working, we are not finished yet. For personalizing the whole thing you should: <br>
1. Add those lines to your package.yml file:

```yml
variables:
  packageName: "yourPackageName"

questParameters:
  questDisplay: "STONE" 
  questName:
    pl: "Mój pierwszy quest"
    en: "My first quest"
  questDesc:
    pl: |-
      Jest wspaniały
    en: |-
      Is awesome
```

* **packageName** - it is required that you set this variable to your package name. <br>
* **questDisplay** - can be any valid minecraft material apart from AIR, it changes the way your quest displays in menu. <br>
* **questName** - this part sets the way your quest will be named in the menu, supports multiple languages as shown above, simply add bq supported language tag like pl, en, fr, de, etc and add your name in language you want. (supports variables) <br>
* **questDesc** - this part sets description for your quest and same as questName supports multiple languages. (supports variables as well) <br>
## This part should set your quest display inside of the menu. And now for events that we have declared in the template that are required for the plugin to work: <br>
### This is the part that you can actually change to your likings quite safely if you keep the structure of events and names intact
