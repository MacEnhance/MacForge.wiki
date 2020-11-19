## Uninstalling

- Trashing `MacForge.app` will stop it from loading into applications 
- To fully remove all MacForge plugins and additional components also delete the following

```zsh
~/Library/Application Support/MacForge
/Library/Application Support/MacEnhance
/Library/PrivilegedHelperTools/com.w0lf.MacForge.Injector
/Library/LaunchDaemons/com.w0lf.MacForge.Injector.plist
``` 

- To restore System Integrity Protection
    - Open `Terminal.app` and run the command
    - `sudo defaults delete /Library/Preferences/com.apple.security.libraryvalidation.plist`
    - Boot to recovery mode by rebooting and holding down `⌘ + R`
    - Open the `Terminal` from the menubar and run the command
    - `csrutil enable`
    - Reboot