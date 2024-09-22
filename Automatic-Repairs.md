> **Note:** The following page details RepairKit's default settings for Automatic Repairs and may be outdated.
> 
> If you want to change any aspect of the repair, modify the configuration files in the config folder.
> 
> **Only modify these files if you know what you are doing.**

## Automatic Repairs

This section details every aspect of RepairKit's Automatic Repairs feature.

All of the following changes are applied shortly after starting the Automatic Repair.

You can view the [source code for the Automatic Repairs here](https://github.com/Foulest/RepairKit/blob/main/src/main/java/net/foulest/repairkit/panels/AutomaticRepairs.java).

***

### Restore Point

After starting the Automatic Repair, RepairKit creates a [Restore Point](https://support.microsoft.com/en-us/windows/use-system-restore-a5ae3ed9-07c4-fd56-45ee-096777ecd14e).

You can revert all RepairKit's changes if anything goes wrong using System Restore.

***

### Delete System Policies

System policies are restrictions to your system that are applied via specific registry keys.

Here are all of RepairKit's changes to your system policies:

* Deletes policies related to Microsoft Management Console (MMC)
* Deletes policies under the Microsoft Windows System
* Deletes policies restricting Google Chrome
* Deletes policies disabling Recycle Bin
* Deletes policies disabling Registry Editor
* Deletes policies disabling Task Manager
* Deletes policies disabling Command Prompt
* Deletes policies restricting access to Control Panel applets
* Deletes policies hiding Folder Options in Windows Explorer
* Deletes policies disabling System Restore
* Deletes policies restricting specific drivers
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
* Apps from over 250+ third-party publishers

***

### Repair Disk Issues

Repairing disk issues is a multi-stage check.

* First, it checks if the WMI repository is consistent.
  * If it is, no repair is needed.
  * If it isn't, the repository is salvaged.

* Second, it checks for issues using the System File Checker.
  * If nothing is found, no repair is needed.
  * If issues are present, it restores disk health using DISM.

***

### Run Registry Tweaks

Here's a summary of every registry tweak RepairKit applies:

* Disables Windows telemetry and improves privacy settings
  * Deletes SIUF period configuration
  * Sets SIUF number of occurrences to zero
  * Disables HTTP Accept-Language header transmission
  * Restricts implicit ink and text collection
  * Disables contact harvesting
  * Disables insights collection
  * Disables Text Input Processor collection
  * Disables Windows Media Player usage tracking
  * Disables detailed feedback for the Narrator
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
  * Sets CompatTelRunner debugger to task kill
  * Sets DeviceCensus debugger to task kill

* Patches security vulnerabilities
  * Hides the Administrator and Guest accounts
  * Enables Microsoft Update Service
  * Disables AutoRun for all drive types
  * Enables Advanced Startup for BitLocker
  * Enables Data Execution Prevention (DEP)
  * Disables always-elevated privilege for Windows Installer
  * Enables hardware-enforced DEP
  * Disables basic authentication for Windows Remote Management
  * Restricts anonymous access to security information
  * Sets a higher Lan Manager compatibility level
  * Disables storage of Lan Manager hashes
  * Enables Exception Chain Validation
  * Restricts anonymous access to the Security Account Manager (SAM)
  * Disables Remote Desktop connections
  * Restricts Lan Manager null session access

* Deletes telemetry & recent files logs
  * Deletes Adobe MediaBrowser's most recently used (MRU) list
  * Deletes Direct3D's most recent application list
  * Deletes Windows Media Player's recent file list
  * Deletes Windows Media Player's recent URL list
  * Deletes Search Assistant MRU list
  * Deletes Paint's recent file list
  * Deletes Regedit's recent key list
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
  * Disables voice activation above the lock screen
  * Disables voice activation
  * Hides Cortana button
  * Disables Bing search integration
  * Disables Cortana functionality
  * Disables device history
  * Disables search history view
  * Disables voice shortcuts
  * Disables device search history
  * Disables SafeSearch mode
  * Disables Cortana through the policy manager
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
  * Disables tracking of documents in the Start menu
  * Disables tracking of programs in the Start menu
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

***

### Run Service Tweaks

RepairKit will automatically disable obsolete and privacy-invasive services.

Here's a summary of every service RepairKit disables:

* Connected User Experiences and Telemetry (DiagTrack)
* Downloaded Maps Manager (MapsBroker)
* Program Compatibility Assistant Service (PcaSvc)
* Remote Access (RemoteAccess)
* Remote Registry (RemoteRegistry)
* Retail Demo (RetailDemo)
* Visual Studio Standard Collector Service (VSStandardCollectorService150)
* Windows Media Player Network Sharing Service (WMPNetworkSvc)
* Diagnostics Hub Standard Collector Service (diagnosticshub.standardcollector.service)
* Diagnostic Execution Service (diagsvc)
* WAP Push Message Routing Service (dmwappushservice)
* File History Service (fhsvc)
* TCP/IP NetBIOS Helper (lmhosts)
* Problem Reports Control Panel Support (wercplsupport)
* Windows Error Reporting (wersvc)

***

### Run Settings Tweaks

Here's a summary of every setting tweak RepairKit applies:

* Disables various telemetry tasks
  * Disables Microsoft Compatibility Appraiser
  * Disables ProgramDataUpdater
  * Disables StartupAppTask
  * Disables Consolidator
  * Disables UsbCeip
  * Disables Device Information task
  * Disables Windows Error Reporting QueueReporting
  * Opts out of .NET CLI telemetry
  * Opts out of PowerShell telemetry

* Disables outdated and vulnerable Windows features
  * Disables Internet Explorer
  * Disables PowerShell V2
  * Disables SMB1 Protocol
  * Disables Telnet Client
  * Removes Steps Recorder
  * Removes Internet Explorer Browser
  * Removes Math Recognizer
  * Removes WordPad
  * Removes Print and Scan

* Resets network settings
  * Resets Winsock
  * Resets IP settings
  * Flushes DNS cache
  * Deletes broken Wi-Fi registry key
  * Removes DNI_DNE network component

* Miscellaneous changes
  * Fixes micro-stuttering in games
  * Enables scheduled defrag
  * Re-registers ExplorerFrame.dll
  * Deletes the controversial 'defaultuser0' account
  * Clears the Windows product key from registry
  * Resets Windows Media Player
  * Disables NetBios for all interfaces

***

### Scan with Windows Defender

RepairKit automatically runs a Quick Scan with Windows Defender.

But before scanning, it applies the following security settings:

* Sets Windows Firewall to recommended settings
  * Enables Windows Firewall for Domain, Private, and Public profiles

* Sets Windows Defender to recommended settings
  * Hardens the cloud blocking level and timeout
  * Hardens the default threat action settings
  * Hardens the default MAPS reporting settings
  * Hardens the submit samples consent settings
  * Enables archive scanning
  * Enables behavior monitoring
  * Enables block at first seen
  * Enables network protection
  * Enables PUA protection
  * Enables email scanning
  * Enables IOAV protection
  * Enables real-time monitoring
  * Enables removal drive scanning
  * Enables mapped network drive scanning
  * Enables network file scanning
  * Enables script scanning
  * Disables file hash computation
  * Disables low CPU priority

* Sets Windows Defender ASR rules to recommended settings:
  * Enables advanced protection against ransomware
  * Blocks Adobe Reader from creating child processes
  * Blocks all Office applications from creating child processes
  * Blocks executable content from email client and webmail
  * Blocks execution of potentially obfuscated scripts
  * Blocks JavaScript or VBScript from launching downloaded executable content
  * Blocks Office applications from creating executable content
  * Blocks Office applications from injecting code into other processes
  * Blocks Office communication application from creating child processes
  * Blocks persistence through WMI event subscription
  * Blocks untrusted and unsigned processes that run from USB
  * Blocks Win32 API calls from Office macros
  * Disables blocking credential stealing from the Windows local security authority subsystem
  * Disables blocking executable files from running unless they meet a prevalence, age, or trusted list criterion
  * Disables blocking process creations originating from PSExec and WMI commands
  * Warns against abuse of exploited vulnerable signed drivers
  * Warns against Webshell creation for servers

***