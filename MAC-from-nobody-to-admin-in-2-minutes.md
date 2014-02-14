### RESET THE PRAM AND NVRAM
If accessing single user mode is password protect it, you will have to change system config, usually by changing amount of RAM on your MAC (good luck with a new soldered memory MBPs).

Once you have successfully changed the amount of RAM, and preferably closed the case back up, turn the computer on.
Once you hear the chime signaling that the computer is turning on hold `CMD+Option+P+R`.
Hold them down until the computer restarts and you hear the chime for a second time.
Immediately after you hear this second chime release the keys, then quickly press them again.
Wait until it restarts and you hear a third chime. Then repeat for a fourth time. (Note: This is resetting your computer’s PRAM and NVRAM)

### The Actual Magic

Hold the Command (Apple) key and the “s” key to go into the single user mode.
Mount system, change group membership:

`mount -uw /`  
`launchctl load /System/Library/LaunchDaemons/com.apple.DirectoryServices.plist`  
`dscl . -append /Groups/admin GroupMembership username`  
`reboot`