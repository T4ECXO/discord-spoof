# Discord Spoof

A Windows Forms activity test utility with launchers for nineteen application names.
The included executables are dummy processes, not the actual games or browser.
Discord detection and quest completion are unverified.

## Run

1. Download the project and keep its folder structure intact.
2. Open the `Start … .cmd` launcher for the application you want to test.
3. Open additional launchers to run multiple different activities at the same time.
   Each activity has its own window and timer. Close a window to stop only that activity.
   Starting the same activity twice is blocked.

Running multiple processes does not guarantee simultaneous Discord quest credit.
Check each quest's progress in Discord.

The window displays local elapsed time, not Discord quest progress.
See [อ่านก่อนใช้.txt](อ่านก่อนใช้.txt) for the original Thai instructions.

## Source

`ActivityTest.cs` contains the Windows Forms implementation. The process name
selects the displayed application. The utility does not connect to the network
or modify Discord.

The project includes launchers and small prebuilt executables for Roblox,
MapleStory Classic World, Where Winds Meet, Honkai: Star Rail, Deadzone Rogue 2,
Arknights: Endfield, Once Human, Delta Force, Firefox, EA Sports FC 27, ASPHALT LEGENDS,
Fortnite, Zenless Zone Zero, Petit Planet, Marvel Rivals, Invokers: Titan Legacy,
Silver Palace, Wuthering Waves, and Stranger Than Heaven Prologue Demo.
