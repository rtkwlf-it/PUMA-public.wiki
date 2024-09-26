## Running PUMAmain as a Jamf Policy

1) Create a policy with a script payload of [PUMAmain.sh](https://github.com/rtkwlf-it/PUMA-public/blob/main/P.U.M.A.%20Resources/PumaMain.sh)

2) Set the trigger to Custom event label or your choosing

3) Scope this policy to all computers and all users

> This will allow you to have other policies call on this source policy to run PUMAmain.sh<br />
> This makes it easier to update PUMAmain when new versions release

## Running Puma Source Policy at Recurring Check-in

1) Create a policy with a Files and Processes payload 

2) Set Execute Command in the payload to: `jamf policy -event "x"` <br /> Where `x` is the custom event set in the previous policy.

3) Set the trigger to Recurring Check-in

4) Set Client-Side Limitations if you only want PUMAmain running on specific days

5) Scope to desired group

## Running Puma Source Policy via Self Service
> PUMAmain will detect that if it is running from Self Service and ignore any set Scan Schedules via Managed Preferences.

1) Create a policy with a Files and Processes payload 

2) Set Execute Command in the payload to: `jamf policy -event "x"` <br /> Where `x` is the custom event set in the previous policy.

3) Configure Self Service tab to your liking

4) Scope to desired group