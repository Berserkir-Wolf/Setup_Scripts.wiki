## Function

This script will take files from a document library in one Sharepoint site, and move it to either another document library in that site or to another library in an entirely different site.

## Status

This script is not functional at time of publish. Cross-site permissions are a strange beast to work with with the Sharepoint powershell interface.

## Parameters

- SourceSiteUrl  
This is for the URL of the SharePoint site you are moving files from  
- DestinationSiteUrl  
This is for the URL of the SharePoint site you are moving files to  
- SourceLibrary  
This is for the name of the SharePoint document library you are moving files from  
- DestinationLibrary  
This is for the name of the SharePoint document library you are moving files to
- LogFile  
This is for wherever you'd like the script to log file moves to.  
The default is "D:\Setup_Tools\SharePointMigration.log"