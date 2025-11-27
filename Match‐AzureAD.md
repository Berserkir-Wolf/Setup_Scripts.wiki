## Function

This script will add a new UPN suffix to a local Active Directory, update all users in the specified OU to use the new UPN, then take the ObjectGuid from every user in that OU and Base64 encode it before using that encoded string to attach to the matching UPN in Azure/Entra with the converted object as the OnPremisesImmutableID.  
Following this script running, if you install the Entra Connect tool, all users should be hard matched successfully using that ImmutableID.
Note that this is not always necessary, as some directories sync happily on their own - this is only needed on problematic sites where automatic UPN matching fails (more common on legacy sites still using .local domains internally).

## Status

This script is fully functional at time of publish. I cannot guarantee that Microsoft won't change the commands at some point, unfortunately.

## Parameters

- OU  
This is the Organisational Unit to search for local users. It must be entered in full Distinguished Name format (e.g. "OU=Users_Staff,DC=domain,DC=local").
- UPN  
This is the new UPN suffix to attach to the domain and shift all the users to.  
It should be the same as the mailaddress used to sign on in Azure/Entra/365.