## Function

When a domain/tenant is set up via some providers (like GoDaddy), they're set up as a _federated_ domain - which means that the manual admin panels get redirected to the provider ones.  
This can make it near impossible to remove the relationship with the provider.  
This script connects to the Microsoft.Graph endpoint, queries the domains attached, and allows for changing the domain from 'Federated' to 'Managed' - meaning you can actually manage the full 365 tenant and subscriptions over and above what the existing provider is able to provide (or be able to switch providers away from them).

## Status

This script is fully functional at time of publish. I cannot guarantee that Microsoft won't change the commands at some point, unfortunately.

## Usage

This script just needs to be run. It'll ask you to sign in to a 365 tenant interactively, and get the Microsoft Graph domain automatically.  
It will then ask what domain you wish to convert to a managed domain instead of a federated one (which is the public domain name, not the 'onmicrosoft.com' one).

It will update that domain (if found in the tenant) to 'managed', query Microsoft Graph to confirm the change, and disconnect from the Graph session.