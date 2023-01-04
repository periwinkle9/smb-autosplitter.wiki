## The timer is not starting or splitting at all
Check that you are using a [[supported emulator version|Supported Emulators]]. For FCEUX, this means downloading one of the release builds (one of the first few links on the download page), not an interim build (the "Windows 32-bit/64-bit" download links).

Also check that the file path to the emulator does not contain any non-UTF-8 characters (such as Chinese characters). This is a LiveSplit bug and will hopefully be fixed in a future update.

If none of the above resolved your issue, please perform the following troubleshooting steps:
1. Download and run [DebugView](https://learn.microsoft.com/en-us/sysinternals/downloads/debugview).
2. With LiveSplit open and the autosplitter activated, close the emulator completely (if it is open) and then open the emulator. (Loading the game ROM is not necessary at this step.)
3. Note any relevant messages that pop up in DebugView and make an issue detailing what you see. (You can ignore any messages that say "The handle is invalid" or anything along those lines.)

## The timer splits early! My sum of best is lower than it should be!
The timer only *appears* to split early because humans have slower reaction times and thus tend to split late.

For example, a perfect 1-1 without flagpole glitch will typically be split around 29.7s by a human. However, the autosplitter will usually split at around a low 29.6 or high 29.5. The actual time for this split, according to a TAS, is 29.568s (1777 frames). If you don't believe me, go to the YouTube video of any SMB run that played this framerule of 1-1, and use the `,` and `.` keys to step frame-by-frame to find the frame that the "WORLD 1-2" black screen text first appears, and notice what time is on the timer.

It's also important to note that the autosplitter does not (and cannot) split frame-perfectly. Often it will be a couple of frames late starting the timer or hitting a split. Over time, this will cause all of your best segments to be several frames shorter than they should be. For this reason, your sum-of-best calculation within LiveSplit will be lower than your true sum-of-best. This will be especially true if you previously were splitting manually but then decided to start using the autosplitter.

## The timer doesn't split at the end of 1-2/4-2 when I want it to
The autosplitter by design does not split at the black screen when exiting 1-2 or 4-2 via a warp zone. This timing would be before the framerule effect happens ("before the bus has left the station", as they say) and so it would not give you a correct indication of whether you got your desired framerule in that level. For this reason, the most commonly used timing for this split is at the start of the next level, which is where this autosplitter will split.