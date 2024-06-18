## Automatic Repairs

This section details every aspect of RepairKit's Automatic Repairs feature.

All of the following changes are applied shortly after starting the Automatic Repair.

***

### Restore Point

After starting the Automatic Repair, RepairKit creates a [Restore Point](https://support.microsoft.com/en-us/windows/use-system-restore-a5ae3ed9-07c4-fd56-45ee-096777ecd14e).

If anything goes wrong, you can revert all RepairKit's changes.

***

### Delete System Policies

System policies are restrictions to your system applied via certain registry keys.

Here are all of RepairKit's changes to your system policies:

* Deletes policies related to Microsoft Management Console (MMC)
* Deletes policies under Microsoft Windows System
* Deletes policies restricting Google Chrome
* Deletes policies disabling Recycle Bin
* Deletes policies disabling Registry Editor
* Deletes policies disabling Task Manager
* Deletes policies disabling Command Prompt
* Deletes policies restricting access to Control Panel applets
* Deletes policies hiding Folder Options in Windows Explorer
* Deletes policies disabling System Restore
* Deletes policies restricting certain drivers
* Restores default icon settings and visibility of hidden files
* Restores Winlogon system policies to default settings
* Restores User Account Control to default settings

***

### Remove Bloatware

RepairKit will automatically uninstall bloatware on your system.

Here are all of the bloatware apps that RepairKit removes:

* 3D Builder
* AI Copilot Provider
* Actipro Software
* Bing Finance
* Bing News
* Bing Sports
* Bing Weather
* Candy Crush Saga
* Candy Crush Soda Saga
* Communications Phone
* Cortana
* Duolingo
* Eclipse Manager
* Feedback Hub
* Flipboard
* Get Help
* Get Started
* GroupMe
* iHeartRadio
* Maps
* Messaging
* Microsoft 3D Viewer
* Microsoft Advertising
* Microsoft Solitaire Collection
* Microsoft To-Do
* Mixed Reality Portal
* Network Speed Test
* Office Sway
* OneConnect
* OneNote
* Paint 3D
* Pandora
* People
* Print 3D
* Remote Desktop
* Shazam
* Skype
* Twitter
* Wallet
* Windows Phone
* And over 250+ third-party publishers

***

## Repair Disk Issues

Repairing disk issues is a multi-stage check.

* First, it checks if the WMI repository is consistent.
  * If it is, no repair is needed.
  * If it isn't, the repository is salvaged.

* Second, it checks for issues using the System File Checker.
  * If nothing is found, no repair is needed.
  * If issues are present, it restores disk health using DISM.

***

## Run Registry Tweaks

Here's a summary of every registry tweak RepairKit applies:

* Disables Windows telemetry and improves privacy settings
  * Deletes SIUF period configuration
  * Sets SIUF number of occurrences to zero
  * Disables HTTP Accept Language header transmission
  * Restricts implicit ink and text collection
  * Disables contact harvesting
  * Disables insights collection
  * Disables Text Input Processor collection
  * Disables Windows Media Player usage tracking
  * Disables detailed feedback for Narrator
  * Resets acceptance of personalization privacy policy
  * Resets online speech privacy acceptance
  * Disables advertising ID
  * Disables background access applications
  * Disables silent app installations
  * Disables soft landing content delivery
  * Disables subscribed content delivery
  * Disables system pane suggestions
  * Disables toast notifications for diagnostic tracking
  * Disables taskbar discovery features
  * Disables pen workspace app suggestions
  * Disables tailored experiences with diagnostic data
  * Disables user profile engagement
  * Disables Bluetooth advertising
  * Disables system experimentation
  * Disables Wi-Fi network manager social network opt-in
  * Sets diagnostic tracking authorization
  * Disables AutoLogger for diagnostic tracking
  * Disables diagnostic tracking services
  * Disables full control in remote assistance
  * Disables remote assistance help requests
  * Sets CompatTelRunner debugger to taskkill
  * Sets DeviceCensus debugger to taskkill

* Patches security vulnerabilities
  * Hides the Administrator and Guest accounts
  * Disables Windows Script Host
  * Enables Microsoft Update Service
  * Disables AutoRun for all drive types
  * Enables Advanced Startup for BitLocker
  * Enables Data Execution Prevention (DEP)
  * Disables always elevated privilege for Windows Installer
  * Enables hardware-enforced DEP
  * Disables basic authentication for Windows Remote Management
  * Restricts anonymous access to security information
  * Sets a higher Lan Manager compatibility level
  * Disables storage of Lan Manager hashes
  * Enables Exception Chain Validation
  * Restricts anonymous access to Security Account Manager (SAM)
  * Disables Remote Desktop connections
  * Restricts Lan Manager null session access

* Deletes telemetry & recent files logs
  * Deletes Adobe MediaBrowser most recently used (MRU) list
  * Deletes Direct3D most recent application list
  * Deletes Windows Media Player recent file list
  * Deletes Windows Media Player recent URL list
  * Deletes Search Assistant MRU list
  * Deletes Paint recent file list
  * Deletes Regedit recent key list
  * Deletes Regedit favorites list
  * Deletes Wordpad recent file list
  * Deletes Explorer last visited PIDL MRU list
  * Deletes Explorer last visited PIDL MRU legacy list
  * Deletes Explorer open/save MRU list
  * Deletes Explorer map network drive MRU list
  * Deletes Explorer run MRU list
  * Deletes Explorer typed paths
  * Deletes Explorer recent documents list

* Disables certain search and Cortana functions
  * Disables speech model downloads
  * Disables default voice activation
  * Disables voice activation above lockscreen
  * Disables voice activation
  * Hides Cortana button
  * Disables Bing search integration
  * Disables Cortana functionality
  * Disables device history
  * Disables search history view
  * Disables voice shortcuts
  * Disables device search history
  * Disables SafeSearch mode
  * Disables Cortana through policy manager
  * Disables voice input during OOBE

* Disables Windows Error Reporting
  * Disables sending additional error data
  * Disables error reporting logging
  * Sets default consent for error reporting to zero
  * Overrides default consent behavior for error reporting

* Disables certain File Explorer features
  * Disables showing frequent folders
  * Disables use of PowerShell in Win+X menu
  * Shows file extensions for known file types
  * Disables sync provider notifications
  * Disables tracking of documents in Start menu
  * Disables tracking of programs in Start menu
  * Disables autoplay for all media and devices
  * Hides 3D Objects folder in This PC

* Patches Spectre & Meltdown vulnerabilities
  * Sets FeatureSettingsOverrideMask for memory management
  * Sets minimum VM version for CPU-based mitigations
  * Configures memory management feature settings override for Intel CPUs
  * Configures memory management feature settings override for AMD CPUs
  * Configures memory management feature settings override for ARM CPUs

* Modifies Windows networking settings
  * Sets IRP stack size for LanmanServer
  * Sets default time-to-live (TTL) for TCP/IP packets
  * Sets maximum user port for TCP/IP
  * Enables TCP window scaling and timestamps

* Sets certain services to start automatically
  * Resets Windows Search setup status
  * Sets Windows Search service to start automatically
  * Sets Volume Shadow Copy service to start automatically
  * Sets Plug and Play service to start automatically

* Miscellaneous changes
  * Resets the Recycle Bin's icons
  * Disables the weather and news widget
  * Disables Game DVR
  * Disables lock screen toasts
  * Disables Sticky Keys
  * Disables mouse acceleration
  * Restores the keyboard layout
  * Enables VRR optimization for DirectX
  * Enables Storage Sense
  * Fixes a battery visibility issue