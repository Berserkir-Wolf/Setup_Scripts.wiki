## Function

This script uses the Microsoft Graph API to get a list of all users in a Microsoft Entra Tenant and retrieve what methods of MFA are set up for each user, dumping out to a csv file.  

This does not check which method is set as primary, and because of how Microsoft Graph reports it it does not format it nicely by default (not all columns will line up, at least for now).

## Status

This script is partially functional, as is the other MFA script. The two are in the process of being refined and merged.

## Parameters

- CSVFile  
This is where the script will dump the report of what each users MFA Methods are.  
By default, this file is C:\Tools\MFAUsers_*yyyyMMddHHmm*.csv. The script will build the timestamp automatically.  

