* [Why are you redirected here] (https://github.com/GSA/data.gov/wiki/Switching-to-Main-UAT-Data.gov-Catalog-Instance#why-are-you-redirected-here) 
* [Why Second UAT Catalog Instance is being shutdown] (https://github.com/GSA/data.gov/wiki/Switching-to-Main-UAT-Data.gov-Catalog-Instance#why-second-uat-catalog-instance-is-being-shutdown)
* [Account Setup and Permissions on main UAT] (https://github.com/GSA/data.gov/wiki/Switching-to-Main-UAT-Data.gov-Catalog-Instance#account-setup-and-permissions-on-main-uat)
* [Creating a new user on main UAT] (https://github.com/GSA/data.gov/wiki/Switching-to-Main-UAT-Data.gov-Catalog-Instance#creating-a-new-user-on-main-uat)
* [Will my existing data from second UAT be migrated? ] (https://github.com/GSA/data.gov/wiki/Switching-to-Main-UAT-Data.gov-Catalog-Instance#will-my-existing-data-from-second-uat-be-migrated-)

## Why are you redirected here

Data.gov REI team will not be maintaining the second UAT CKAN catalog https://ckan-fe-data-uat.reisys.com/ from 02/01/2015, we request you to switch to this main UAT instance http://uat-catalog-fe-data.reisys.com/ for your testing purposes.  See the below "Account Setup and Permissions on main UAT" section to get access to the right organization in the main UAT instance if you don't have it already.

## Why Second UAT Catalog Instance is being shutdown

Data.gov had been supporting two UAT CKAN Catalog instances for over an year now, the second UAT instance https://ckan-fe-data-uat.reisys.com/ was introduced over an year ago mainly for Data.json harvesting purposes, now that the data.json harvesting is in stable state decided to consolidate them into one, which is the main UAT instance we have had since beginning @ http://uat-catalog-fe-data.reisys.com/, and this instance is regularly updated to be in sync with the data.gov live catalog.

## Account Setup and Permissions on main UAT

Since both the UAT instances use the same credential system, your existing username and password should work fine on this main UAT instance http://uat-catalog-fe-data.reisys.com/,  however once you are logged in you would need to contact data.gov.support <data.gov.support@reisystems.com> to get Editor or Admin permissions on the corresponding organization where you would like to create harvest sources and test the data.

## Creating a new user on main UAT

If you don't have any existing account on UAT and would like to get publisher permission to test data.json or geospatial data harvesting, follow  the below steps to get access.
* 1. Register as a Publisher at https://uat-idm-datagov.reisys.com/user/register , account  will go for pending  approval
* 2. Once you receive an approval email, set your password on the account following the link in the email.  
**Note:** If you dont receive an approval email in 24 hrs, please contact  us at the below email address.
* 3. Login to http://uat-catalog-fe-data.reisys.com/user/login and send an email to data.gov.support <data.gov.support@reisystems.com>  to get right access (Editor or Admin) to your organization.

## Will my existing data from second UAT be migrated ?

As both UAT sites are desired for testing the functionality before moving the data to live data.gov site, we will not be migrating any existing data from https://ckan-fe-data-uat.reisys.com/ to http://uat-catalog-fe-data.reisys.com/