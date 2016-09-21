# 0.1.12.4 (Hopespeak)
## Add
* Option to decide the content of modernization message (Status growth or remainder)

## Modified
* No border blinking at the dead end node
* Place record database in a folder named with the current version
* Little bigger font size in status bar

## Fixed
* Cannot to mute in Win 7
* Some users may have disabled _Network Location Awareness_ service

# 0.1.12.3 ~ 0.1.12.1 (Hopespeak)
## Add
* Prevent a cat when the network is unavailable
* You can enable a feature in the setting, which shows fatigue next to the ship name in the battle information
* Filter feature for construction, development and sortie history
* The window's border will blink when your ship get heavy damage
* Basic part of sortie consumption record

## Modified
* More detail information in quest tab
* Show maximum status and the remainder of status instead in modernization message
* In ship overview, the level sorting behaves like the game

## Fixed
* The window shows different after the laptop sleeping

# 0.1.11.4 ~ 0.1.11.3 (Tiramisu)
## Add
* Close and refresh confirmation
* Remember ship/equipment overview window position and selected types
* Request blocking list

## Modified
* Add materials icon to construction and development message in status bar
* Show count of bucket reward to expedition result message in status bar
* New preference file storage format
* Port modification confirmation

## Fixed
* Active quest kept showing after cancelling it in active quest page
* No unhandled exception message dialog in browser process
* Max plane count didn't update after being remodelled

## Known Issue
* It has higher memory usage than the older versions

# 0.1.10.6 (Tiramisu)
## Add
* Some quest progress tracking (Temporary)
* List heavily damaged ship in warning
* Show heavily damaged ship warning in map selection

## Modified
* Adapt to the lasest game update on quest system

## Fixed
* Something wrong in aviation reconnaissance node
* Notify icon kept showing

# 0.1.10.4 (Tiramisu)
## Add
* Support a new API since the lastest official update
* Suppress refresh confirmation
* Tooltip of fuel and bullet
* File/folder picker in preference window
* Some filters in ship overview

## Modified
* Use orange to plane count instead
* Show practice XP in S rank
* Improve performance of ship/equipment overview

## Fixed
* Battle information got wrong when the first node is whirlpool

# 0.1.10.3 (Tiramisu)
## Add
* Option to show battle information and drop
* Update ships' HP in overview page in battle result part
* Stay-on-top button

## Modified
* All record window can automatically update

## Fixed
* Error occured when playing custom notification sound
* Program would crash after a certain time when there's a squadron which is being relocating and check air-base for some times
* Failed to open screenshot tool
* Escort success event was vanished in World 1-6

# 0.1.10.2 (Tiramisu)
## Fixed
* Press Alt key would make something frozen
* Battle detail data in the database was nothing

# 0.1.10 (Tiramisu)
## New
* Portrait screen UI
* Notification sound customization
* Resources difference tooltip
* Taskbar icon flash if there is heavily damaged ship
* Fleet speed display
* Ship's repair time in ship overview
* Support fighter power of seaplane fighter
* Resources history table
* Font preference
* LBAS and AS in battle information
* Air-base tab
* Show damage control icon next to heavily damaged ship's name in battle information
* Anchorage repair timer
* Prevent pane from being closed or minimized
* Quest progress manual controller
* Fatigue recovery notification
* Max fatigue preference
* More colorful morale/fatigue value

## Fixed
* A serious memory leak from many times of sortie
* Got a black screen if the cache system is in full trust mode
* Battle information got blank in opening night battle
* Night battle and aerial attack showed incorrect rank
* Equipment overview got blank with new equipment
* Ship's name didn't update after remodelled
* Battle information got wrong in resources node
* Starting a sortie whose first node is battle with support expedition made battle info not work
* There were some bugs when organizing fleet
* Equipment count didn't update after a sortie

## Modified & Improved
* Move fleet tab into overview tab
* Reduce CPU usage when changing equipment
* Bigger font size
* Show enemy fleet with different formation in one column
* Show character ID of node only if possible
* Hide fleet's fatigue status during a sortie
* Show map's HP next to map name during a sortie