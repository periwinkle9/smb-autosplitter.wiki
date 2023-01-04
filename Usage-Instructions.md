# Enabling the Autosplitter
## From the Edit Splits Window (Recommended)
LiveSplit can download the autosplitter script automatically, saving you the hassle of having to download and update it yourself. To do so:
1. Right-click LiveSplit, and click "Edit Splits..."
2. Make sure that the game name is set to "Super Mario Bros." (written exactly like that, without the quotes)
3. Underneath the timer starting value, you should see a block of text saying "(NES) SMB1 autosplitter for various emulators and categories (by periwinkle)". Click "Activate" next to it to enable the autosplitter.
If you do not see this text (i.e., if it says "There is no Auto Splitter available for this game"), double-check that you wrote the game name correctly in the previous step.
4. Click OK to close the Splits Editor window.

## Manual Installation
In cases where the autosplitter cannot be activated automatically from the Edit Splits window (e.g., if running a romhack, category extension, or SMB2J), you can download and add the autosplitter manually:
1. Download the [SuperMarioBros.asl](https://github.com/periwinkle9/smb-autosplitter/raw/main/SuperMarioBros.asl) file (right-click that link and click "Save link as"), and place the file somewhere safe on your computer.
2. Right-click LiveSplit, and click "Edit Layout..."
3. Click the "+" button on the left-hand side to add a new layout component, and navigate to "Control" > "Scriptable Auto Splitter".
4. Click "Layout Settings" at the bottom left, and go to the "Scriptable Auto Splitter" tab.
5. Next to "Script Path:", click "Browse..." and select the file that you saved in Step 1.
6. Click OK to close the Layout Settings window, and then OK to close the Layout Editor window.

# Choosing Where to Split Between Levels
By default, the autosplitter will split at the start of the black screen before the next level unless the previous level ended by taking a warp zone to a different world, in which case it will split upon gaining control of Mario in the next level.
You can instead choose to make the autosplitter always split upon gaining control in the next level by going to the settings:
* If you activated the autosplitter through the Edit Splits window: Go to the Edit Splits window, activate the autosplitter (if not already activated), and click "Settings".
* If you downloaded the autosplitter and added it to your layout manually: Go to the Edit Layout window, click on "Layout Settings", and click on the "Scriptable Auto Splitter" tab.