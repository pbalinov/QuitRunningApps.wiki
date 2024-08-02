### Main Screen

The main screen will show a list of running applications. The list is filtered and displays only regular applications as per Apple’s definition: “The application is an ordinary app that appears in the Dock and may have a user interface.”

<img src="https://github.com/pbalinov/QuitRunningApps/blob/main/External%20Resources/Screenshots/QuitRunningApps%20Screenshot.png" alt="Main screen of the application" width=50% height=50%/>

The list of applications is dynamically updated. When a new application is started, it is added to the list and when an application is closed, it is removed from the list.

Pressing the “Quit Running Apps” button will **inform** the applications from the list to quit normally.

In case any of the applications that are being closed has a document open or some other work in progress - it will not be closed. The application will ask for open document(s) to be saved or discarded and then quit. Each application being closed will handle this process as per its own logic.

<img src="https://github.com/pbalinov/QuitRunningApps/blob/main/External%20Resources/Screenshots/Closing%20Word.png" alt="An example with Microsoft Word" width=80% height=80%/>

The list allows applications to be selected. Selected applications will **not** be informed to quit when the button “Quit Running Apps” is pressed. This means that the **selected** applications will be left **running**.

### Preferences

**General**

“Quit this app after all others.” 

When selected QuitRunningApps application will **quit** after all other applications are informed to quit. It will **not wait** for them to actually quit.

“Quit macOS Finder app also.”

When selected the list of applications will contain also macOS Finder app. It will be closed together with the rest of the applications from the list.

**Updates**

"Check for updates weekly."

The application will automatically check each 7 days if a new version is available on the web site.

**Never Quit**

Select up to 3 applications from the list of installed applications on your Mac. The selected applications will never be shown in the list on the main screen. They will never be quit by this application.

<img src="https://github.com/pbalinov/QuitRunningApps/blob/main/External%20Resources/Screenshots/QuitRunningApps%20Preferences.png" alt="Preferences screen" width=50% height=50%/>

### Updates

Application can check if a new version is pubslished on the web site. The functionality is accessible from the application main menu - "Check for Updates"

The result from the check will be shown on the main screen, informing the user if a new version is available or not. 

In case a new version is available, it can be downloaded from the application web site.

### Help

This User Guide can be opened from application “Help \ User Guide” menu.

Web site can be opened from “Help \ Web Site” menu.