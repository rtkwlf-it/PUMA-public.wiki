### What Will / Won't be covered
This is not a guide on how to get from an app download to package, and automatically upload it to Jamf Pro.<br/>
This page will offer an example of what is required to make a recipe interact with PUMA / PlistUpdater.

---
## How AutoPkg Recipes Interact with P.U.M.A.

AutoPkg recipes do not directly interact with the PUMAmain.sh script.

Instead they generate an app specific script, using the script `PlistUpdater.sh` as a template.

For this script to work as a template in multiple recipes, make sure it is in a folder that can be accessed via your AutoPkg configuration.<br/>
> For organization we store it in our JamfUploader policy templates folder.

## Required Recipes Keys for Plist Updater
The example recipe in this repo, is an example that uploads the newest version of Slack and the PlistUpdater script used by PUMA.

> [!CAUTION]
> This recipe and supporting files are not tested or designed to run with AutoPkg, when cloning this repo.<br/>
> In the Future there will be a test repo that can be cloned / forked to test with PlistUpdater and PUMA.

### Recipe Input Variables

These are usually app specific variables, or direct input paths to templates / files
<br/>

<details>

<summary>Variable Inputs Table with Usage and Descriptions</summary>

| Input Variable        | Usage           |
| ------------- |-------------|
| `NAME` | User friendly name of the actual app.<br />Used when showing the user the app name in PUMA.<br />Used for the package name. |
| `CATEGORY` | Used for the Package category in Jamf Pro. |
|  |  |
| **ALL IN ONE POLICY**| The following variables are used to setup the source policy and self service. |
| `POLICY_NAME ` | Name of the policy in Jamf Pro |
| `POLICY_CATEGORY` | Category for the policy in Jamf Pro<br />Used as the Self Service Category. |
| `GROUP_NAME` | Static or Smart group that the self service policy will be available for. |
| `SELF_SERVICE_DESCRIPTION` | Description for self service if the user clicks the icon vs install. |
| `SELF_SERVICE_DISPLAY_NAME` | Name that the end user will see in self service |
| `POLICY_EVENT_TRIGGER` | Custom event trigger that can be called to run this policy.<br />Used in Plist Updater<br />Used in PUMA to install the update for the user. |
| `SELF_SERVICE_ICON` | File to use for the self service icon.<br />Recommend to store this in the directory for each apps recipes<br />PNG format recommended  |
| `POLICY_TEMPLATE` | This is the `xml` file used to generate the self service and source "*All in one Policy*"<br />We currently use this [template](https://github.com/rtkwlf-it/PUMA-public/blob/main/P.U.M.A.%20Resources/AutoPkg-Test-Resources/Jamf%20Patch%20Templates/JamfPolicyTemplate-no-dock-item-with-trigger.xml) |
| `UPDATE_PREDICATE` | Stops recipe if the package already exists in Jamf Pro.<br />Requires the processor `com.github.grahampugh.jamf-upload.processors/JamfPackageUploader`<br />and processor argument `replace_pkg` set to `false` |
|  |  |
| **Plist Updater** | The following variables are used to fill out the PlistUpdater.sh script template. |
| `PLIST_SCRIPT_NAME ` | Jamf Pro script name for the app specific plist updater script |
| `PLIST_POLICY_NAME` | Jamf Pro policy name for the app specific plist updater policy |
| `PLIST_POLICY_CATEGORY` | Jamf Pro category for the Jamf Pro policy|
| `PLIST_GROUP_NAME` | Static or Smart Group to scope the app specific plist updater policy |
| `PLIST_POLICY_TEMPLATE` | This is the `xml` file used to generate the app specific plist updater policy<br />[current template](https://github.com/rtkwlf-it/PUMA-public/blob/main/P.U.M.A.%20Resources/AutoPkg-Test-Resources/Jamf%20Patch%20Templates/JamfPolicyTemplate-no-dock-item-script-only-plistpatcher.xml) |
| `NAMEFORUPDATER` | Name of the main application process if it is different from the user friendly app name.<br />Ex. Mozilla Firefox vs the process `firefox` |
| `APPPATH ` | Path where PUMA can check for installation and check for the info plist to compare versions |
| `SILENT_MODE` | Lets PUMA know if this app supports updating while it is closed |

</details>

### Recipe Processor Variables

The following keys are required for PlistUpdater, but are not directly input and are filled via the output of AutoPkg Processors.

<details>

<summary>Date and Time</summary>

<br />

The variable `datetime` is the product of running the specific processor `DatetimeOutputter`
PlistUpdater is expecting the specific format `%Y-%m-%d %H:%M:%S` and uses UTC time.
This is recommended to be ran right after the check if the package uploaded.
That way the timestamp plistupdater uses aligns to when the pkg was uploaded to Jamf.

> Example of populating the variable `%datetime%` by running the specific processor
> ```yaml
>   - Processor: com.github.haircut.processors/DatetimeOutputter
>     Arguments:
>       datetime_format: "%Y-%m-%d %H:%M:%S"
>       use_utc: true  
> ```

More information about this specific processor
External link to [DatetimeOutputter AutoPkg Processor by haircut](https://macblog.org/autopkg-datetime/)

</details>

----

## How PlistUpdater.sh is used

This template script can be found [here.](https://github.com/rtkwlf-it/PUMA-public/blob/main/P.U.M.A.%20Resources/AutoPkg-Test-Resources/Jamf%20Patch%20Templates/PlistUpdater.sh)

In short this script creates or updates the plist PUMA is scanning for what updates are available.

The bash variables are substituted with the AutoPkg input variables [above](#recipe-input-variables), along with processor specific variables.  
This script is then ran from a policy that runs once per computer.  
The recipe that uploads this policy and script, is also responsible for flushing the policy.

<details>

<summary>PlistUpdater.sh Variables Code Snippet</summary>

<br />

This is a snippet of the variables section, full code located [here.](https://github.com/rtkwlf-it/PUMA/blob/main/AutoPkg-Test-Resources/Jamf%20Patch%20Templates/PlistUpdater.sh)  

This is an example of the template that is not filled out by the recipe.

```bash
appName="%NAMEFORUPDATER%" # These get replaced by recipe execution
appVersion="%version%" # These get replaced by recipe execution
appPolicyTrigger="%POLICY_EVENT_TRIGGER%" # This gets replace by recipe execution
appBuildDateTime="%datetime%" # This gets replace by recipe execution (UTC)
appTimeStamp=$(date -juf "%Y-%m-%d %H:%M:%S" "$appBuildDateTime" +%s 2>/dev/null)    # This gets filled out when ran on the end users device
appPath="%APPPATH%" # This gets replace by recipe execution
appSilentMode="%SILENT_MODE%" # Integer 0-1 if the application being patched supports updating in the background
```

When a recipe runs the `com.github.grahampugh.jamf-upload.processors/JamfScriptUploader`  
With the script path of `PlistUpdater.sh`  
It will replace the variables that are surrounded by `%`

<details>


<summary>JamfScriptUploader Example Recipe YAML</summary>

<br />

```yaml
  # Upload script template to create/modify plist file
  - Processor: com.github.grahampugh.jamf-upload.processors/JamfScriptUploader
    Arguments:
      script_name: "Deploy Update File for %NAME%"
      script_path: "PlistUpdater.sh"
      replace_script: true
```

</details>
<br />
</details>

<details>

<summary>Recipe Result from PlistUpdater.sh</summary>

<br />

Here is an example for `Slack` version `4.37.94`, <br />
with a Policy trigger of `autopatch_SlackSource`, <br />
and was uploaded `03/19/2024 1:05:18pm(UTC)` <br /> <br />

```bash
appName="Slack" # These get replaced by recipe execution
appVersion="4.37.94" # These get replaced by recipe execution
appPolicyTrigger="autopatch_SlackSource" # This gets replace by recipe execution
appBuildDateTime="2024-03-19 13:05:18" # This gets replace by recipe execution (UTC)
appTimeStamp=$(date -juf "%Y-%m-%d %H:%M:%S" "$appBuildDateTime" +%s 2>/dev/null)    # This gets filled out when ran on the end users device
appPath="/Applications/Slack.app" # This gets replace by recipe execution
appSilentMode="1" # Integer 0-3 if the application being patched supports updating in the background
```
</details>

----

## Helpful External Resources

Additional knowledge from these sources will help with writing recipes for PUMA / PlistUpdater.

- [AutoPkg](https://github.com/autopkg/autopkg)
    > Is a packaging framework that automates several of the manual tasks an admin would otherwise complete before deploying software to systems.
- [JamfUploader](https://github.com/grahampugh/jamf-upload)
    > A set of AutoPkg Processors designed to interact with Jamf Pro APIs.

----