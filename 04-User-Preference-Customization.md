# Allowing Users to Customize Their P.U.M.A Experience

There is a [sample script](https://github.com/rtkwlf-it/PUMA-public/blob/main/P.U.M.A.%20Resources/Preferences/UserPreferences.sh) that users can run from self service to customize the preferences.

There is also an [Extension Attribute](https://github.com/rtkwlf-it/PUMA-public/blob/main/P.U.M.A.%20Resources/Preferences/ExtensionAttributeUserPrefs.sh) that will log if users chose to enable customizations.

## Currently Supported Customization Options

Currently Available Preferences:
- Meeting Update Reminders `Default: Enabled`<br />
   > This disables the small notification reminding you of updates if PUMA runs while you are on a Zoom call.<br />
   > This will not disable enforcement of application patches.

- Critical Updates Override Meeting Call Detection `Default: Disable`<br />
   > This will allow Critical Updates to run while in a meeting.<br />
   > This is for users that want to be up to date as often as possible.

- Use Notification Center `Default: Disabled`<br />
   > This will use Notification Center for all smaller windows of PUMA.<br />
   > This will not disable the larger windows.

> [!WARNING]
> You will need to deploy a configuration profile for Swift Dialog to use Notification Center.<br />
> More information here: [Swift Dialog Wiki](https://github.com/swiftDialog/swiftDialog/wiki/Notifications#approving-and-setting-notification-type-via-mdm)