* [Why are you redirected here] (https://github.com/GSA/data.gov/wiki/Guide-to-creating-an-account-for-and-using-the-test-harvester#create-an-account)
* [Why Second UAT Catalog Instance is being shutdown]
* [Account Setup and Permissions on main UAT]
* [Will my existing data from second UAT be migrated ]

## Why are you redirected here

Data.gov REI team is no longer maintaining the second UAT CKAN catalog at https://ckan-fe-data-uat.reisys.com/, we request you to switch to this main UAT instance http://uat-catalog-fe-data.reisys.com/ for your testing purposes.  See the below "Account Setup and Permissions on main UAT" section to get access to the right organization in the main UAT instance if you don't have it already.

## Why Second UAT Catalog Instance is being shutdown

Data.gov had been supporting two UAT CKAN Catalog instances for over an year now, the second UAT instance https://ckan-fe-data-uat.reisys.com/ was introduced over an year ago mainly for Data.json harvesting purposes, now that the data.json harvesting is in stable state decided to consolidate them into one, which is the main UAT instance we have had since begining @ http://uat-catalog-fe-data.reisys.com/, and this instance is regularly updated to be in sync with the data.gov live catalog.

## Account Setup and Permissions on main UAT

Since both the UAT instance use the same credential system, your existing username and password should work fine on this main UAT instance http://uat-catalog-fe-data.reisys.com/,  however once you are logged in you would need to contact data.gov.support <data.gov.support@reisystems.com> to get Editor or Admin permissions on the corresponding organization where you would like to create harvest sources and test the data.

## Will my existing data from second UAT be migrated 

As both UAT sites are desired for testing the functionality before moving the data to live data.gov site, we will not be migrating any existing data from https://ckan-fe-data-uat.reisys.com/ to http://uat-catalog-fe-data.reisys.com/