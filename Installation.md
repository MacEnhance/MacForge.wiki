## Installation

- Download the [*latest release*](https://github.com/w0lfschild/app_updates/raw/master/MacForge1/MacForge.zip)
- Unzip the download if your browser does not do so automatically
- Open MacForge
- MacForge will ask to be moved to /Applications
- MacForge will ask to install or update helper tools
- Disable [System Integrity Protection](https://www.imore.com/how-turn-system-integrity-protection-macos)
    - Open `Terminal.app` and run the command
    - `sudo defaults write /Library/Preferences/com.apple.security.libraryvalidation.plist DisableLibraryValidation -bool true`
    - Boot to recovery mode by rebooting and holding down `⌘ + R`
    - Open the `Terminal` from the menubar and run the command
    - `csrutil enable --without debug --without fs`
    - Reboot
- Start installing and using plugins