*Gathering source code for CKAN deployments around the United States for better coordination and code sharing.* 

#US Federal Government 

## CFPB
* https://github.com/cfpb/ckan

## DOE
* [National Geothermal Data Repository](http://search.geothermaldata.org/dataset) Source Code?
* [National Energy Technology Laboratory (NETL) Data Exchange](https://edx.netl.doe.gov/) Source Code?
* [National Renewable Energy Laboratory (NREL) Open Energy Information (OpenEI)](https://data.openei.org) Source Code?

## DOI  

* https://github.com/usinterior/ckanext-geodatagov/tree/doi_dev

## GSA

## Data.gov (catalog.data.gov, external)
* [release-datagov](https://github.com/GSA/ckan/tree/release-datagov) The main development branch used for the current catalog.data.gov.

#### Data.gov Extensions [see them all here](http://catalog.data.gov/api/util/status)
* [geodatagov](https://github.com/GSA/ckanext-geodatagov) - Most data.gov specific CKAN customizations are contained within this extension, but the extension also provides additional geospatial capabilities.
  * [z3950_harvester](https://github.com/GSA/ckanext-geodatagov/blob/6748f1f0f781e6e0a6b051dcea753f635eb56c19/ckanext/geodatagov/harvesters/z3950.py)
 * [arcgis_harvester](https://github.com/GSA/ckanext-geodatagov/blob/6748f1f0f781e6e0a6b051dcea753f635eb56c19/ckanext/geodatagov/harvesters/arcgis.py)
 * [waf_harvester_collection](https://github.com/GSA/ckanext-geodatagov/blob/6748f1f0f781e6e0a6b051dcea753f635eb56c19/ckanext/geodatagov/harvesters/waf_collection.py)
 * [geodatagov_geoportal_harvester](https://github.com/GSA/ckanext-geodatagov/blob/6748f1f0f781e6e0a6b051dcea753f635eb56c19/ckanext/geodatagov/harvesters/base.py)
 * [geodatagov_csw_harvester](https://github.com/GSA/ckanext-geodatagov/blob/6748f1f0f781e6e0a6b051dcea753f635eb56c19/ckanext/geodatagov/harvesters/base.py) 
 * [geodatagov_doc_harvester](https://github.com/GSA/ckanext-geodatagov/blob/6748f1f0f781e6e0a6b051dcea753f635eb56c19/ckanext/geodatagov/harvesters/base.py)
 * [geodatagov_waf_harvester](https://github.com/GSA/ckanext-geodatagov/blob/6748f1f0f781e6e0a6b051dcea753f635eb56c19/ckanext/geodatagov/harvesters/base.py)
* [datagov_harvest](https://github.com/GSA/ckanext-harvest)
* [spatial_metadata](https://github.com/GSA/ckanext-spatial/tree/datagov)
* [spatial_query](https://github.com/GSA/ckanext-spatial/tree/datagov)
* resource_proxy
* [spatial_harvest_metadata_api](https://github.com/GSA/ckanext-spatial/tree/datagov)
* recline_preview
* pdf_preview
* googleanalytics
* saml2
* [datajson](https://github.com/GSA/ckanext-datajson) - A CKAN extension for Project Open Data /data.json harvesting and publishing.
* datajson_harvester
* archiver 
* qa
* [ckan_harvester](https://github.com/GSA/ckanext-harvest)
* report
* broken_link_report

## Inventory.data.gov (data.json management, internal) 

#### Inventory.data.gov Extensions [see them all here](https://inventory.data.gov/api/util/status)
* [usmetadata](https://github.com/GSA/USMetadata) - A CKAN extension to support the Project Open Data metadata schema within the CKAN user interface.
* harvest
* ckan_harvester 
* [datajson](https://github.com/GSA/ckanext-datajson)
* datastore
* datapusher 
* stats 
* text_preview
* recline_preview
* googleanalyticsbasic 

### Other Extensions 
* [formats](https://github.com/18F/ckanext-formats) - Formats Plugin for CKAN. This plugin provides a /formats/ link that will list all of the file formats as packages that are known to CKAN. These include standard things like PDF, but more importantly can be a good way to store proprietary or unique formats, as well as resources that point to file specification PDFs, source code, converters, and viewers.
* [report](https://github.com/GSA/ckanext-report)

## HHS

* https://github.com/HHS/ckanext-datajson

## NGDS

* https://github.com/ngds/ckanext-ngds
* https://github.com/ngds/ckanext-mapsearch
* https://github.com/ngds/ckanext-ogcpreview
* https://github.com/ngds/ckanext-metadata
* https://github.com/ngds/ckanext-geoserver
* https://github.com/ngds/CKAN-DataOne
* https://github.com/ngds/ckanext-datastorecsw

## NOAA  

* https://github.com/mwengren/ckanext-geodatagov version=noaa_dev
* https://github.com/mwengren/ckanext-datajson version=noaa_doi_dev_fuhu
trying to merge these changes and 1.1 changes into GSA version
* https://github.com/mwengren/ckanext-spatial version=noaa_dev
newest version at https://github.com/18F/ckanext-spatial - need to finish patches for 1.1 harvest, checking, improvements, etc. and some more testing - will then create a patch to push back to GSA
* https://github.com/mwengren/ckanext-harvest version=master
* https://github.com/mwengren/ckanext-geodatagov-extras version=master
extra misc files like location database and wms viewer war file

# US Local Government
* [Colorado](http://data.opencolorado.org/) *Community-run*
* [Lexington, KY](http://data.lexingtonky.gov/)
* [Santa Cruz, CA](http://data.cityofsantacruz.com/)
* [Houston, TX](http://data.codeforhouston.com/) *Community-run*
* [Philadelphia, PA](https://www.opendataphilly.org/) *Community-run*
* [Washington, D.C.](http://www.opendatadc.org/) *Community-run*

# Other Resources

* [Exentions.CKAN.org](http://extensions.ckan.org/)
* [OKF CKAN Wiki](https://github.com/ckan/ckan/wiki/_pages)
 * [CKAN Extensions](https://github.com/ckan/ckan/wiki/List-of-extensions)
* [CKAN Blog](http://ckan.org/blog/archive/)