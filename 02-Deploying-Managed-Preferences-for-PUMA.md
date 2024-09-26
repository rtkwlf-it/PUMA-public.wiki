> [!NOTE]
> PUMAmain.sh will perform a precheck if the computer has managed preferences before running.<br />
> If the preference is missing it will exit quietly without notifying the user.

PUMA is built to run from Jamf Pro and has a JSON Manifest that can be used to make deploying the settings easier for admins. [Link to the JSON](https://github.com/rtkwlf-it/PUMA-public/blob/main/P.U.M.A.%20Resources/Preferences/pumaManagedPreferences.json)

---
<br />

<details>

<summary>Preference Keys with Descriptions</summary>

| Preference Key   | Type | Usage |
| --------- | ------ | ---- |
| `DEBUG` | Boolean | Enable additional debug output to log file |
| `storeAndCheck` | Boolean | Enable this to maintain enforcement timestamp for the first out of date version the user sees. Even if multiple versions release before enforcement.
| `silentMode` | Boolean | Enable this to update applications that are not open when PUMA runs.
| `plistPath` | String | Path to a Plist where PUMA will check for the updates list. *Path where [Plistupdater.sh](https://github.com/rtkwlf-it/PUMA-public/blob/main/P.U.M.A.%20Resources/AutoPkg-Test-Resources/Jamf%20Patch%20Templates/PlistUpdater.sh) is placing the updates.*
| `supportAppPrefsFileLocation` | String | Path where PUMA can send commands to show notifications to Support App. More information on [Support App](https://github.com/root3nl/SupportApp?tab=readme-ov-file#how-to-populate-support-app-extensions) by Root3.
| `brandIcon` | String | Path to a png that will be used for branding PUMA to users. Setting to `SelfService` will use self service branding.
| `brandHeader` | String | Path to a png that will be used for branding PUMA window headers. Setting to 'SelfService' will use self service branding.
| `patchDelay` | String | Time in seconds for how long should PUMA wait before offering updates to users.
| `patchEnforcement` | String | Time in seconds for how long should PUMA wait before declaring an patch as critical and forcing the user to install with 15 minute delay.
| `pilotUserFile` | String | Path to file, if it exists treat the user as a [Pilot Test User](). All patches will be treated as critical with no deferral option and override any `patchDelay` if set.
| `logLocation` | String | Path to where PUMA will output log information.
| `useNotificationCenter` | Boolean | **User Configurable** *Not deploying this as a managed preference, allows users to set this.* <br /> Enable this to use Notification Center for reminders and dialogs other than the main update dialog.
| `meetingDetection` | Boolean | Enable this to not show updates to users that are in Teams, Webex, or Zoom meetings.
| `criticalOverrideMeetingDetection` | Boolean | **User Configurable** *Not deploying this as a managed preference, allows users to set this.* <br /> Enable this to show critical updates even if a meeting is active.
| `meetingReminders` | Boolean | **User Configurable** *Not deploying this as a managed preference, allows users to set this.* <br /> Enable this to show a notification that updates were postponed due to an active meeting.
| `helpMenuText` | String | This is a text string of what you would want in the help menu for PUMA.
| `bannerText` | String | This is a text string of what you would want branded in the larger windows.
| `backgroundScanSchedule` | String / Array | What days of the week will a background (*Silent Mode*) scan run.
| `loudScanSchedule` | String / Array | What days of the week will a main notification (*Loud Mode*) scan run.
</details>

## Deploying Managed Preferences via Jamf Pro

1) Create a Configuration Profile

2) Add an Application & Custom Settings payload

3) Choose the External Applications option and click add

4) Set the Source dropdown to `Custom Schema`

5) Set the Preferences Domain to `com.it.endpoint.puma`

6) Add the custom JSON Schema found [here](https://github.com/rtkwlf-it/PUMA-public/blob/main/P.U.M.A.%20Resources/Preferences/pumaManagedPreferences.json)

7) Configure the schema as desired

8) Scope to all computer and all users, or to a group of your choosing.