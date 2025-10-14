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

# Configuration
The default settings are designed to match the typical use patterns so that most people can use the autosplitter straight out of the box without having to touch any of the settings. However, some users may want greater control over how or when the autosplitter splits between levels.

How to access these settings depends on how you installed the autosplitter:
* If you enabled it through the Edit Splits window, go to Edit Splits, activate the autosplitter (if not already activated), and then click "Settings" next to the "Deactivate" button.
* If you installed it manually through the Edit Layout window, go to Edit Layout, click "Layout Settings" at the bottom left, and then go to the "Scriptable Auto Splitter" tab.

## Split at level start instead of black screen
By default, the autosplitter will split at the start of the black screen before the next level unless the previous level ended by taking a warp zone to a different world, in which case it will split upon gaining control of Mario in the next level.
Checking this option makes the autosplitter always split upon gaining control in the next level, instead of at the black screen.

## Only split for specific levels
This is for people that prefer to split manually for most levels, but want the autosplitter to split for them in certain levels that are inconvenient to do so. Currently, the options here are to split for 4-2 entering 8-1 (intended for those implementing pl8-1 in their runs), and 8-4 at the axe (i.e., the final split).

With the "Only split for specific levels" box checked, the autosplitter will not split anywhere except for the level(s) checked below, or to start the timer (unless you disable the start split at the top, or use a start delay and start the timer manually).

## Delay intermediate splits to simulate human reaction time
Being controlled by a computer, the autosplitter typically reacts to level changings faster than humans do. For example, for a completion of 1-1 with a 370 on the timer and grabbing the top of the flag, a human will typically split around 29.7 seconds. However, the actual time of the level (from the timer appearing at the start of the level until the "WORLD 1-2" screen pops up) is 29.57 seconds.
Thus, if you were previously splitting manually and then decide to start using the autosplitter, you may notice all of the splits appearing to be "early" by 0.1-0.2s. If you'd like the autosplitter to split closer to human split times, you can check this option to delay all of the autosplitter split timings by 0.1s. Note that this does not apply to the final level, which will always split as soon as the autosplitter detects that you touched the axe.