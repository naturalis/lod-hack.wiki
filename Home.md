Welcome to the lod-hack wiki!
-----------------------------

This is simply intended to aggregate links and info on our respective APIs so we can all find it in one place. 
Feel free to edit this at will.

- Naturalis API docs: http://docs.biodiversitydata.nl/en/latest/
- Naturalis API Javadoc: http://naturalis.github.io/naturalis_data_api/javadoc/

BGBM's stable identifier system and how to get rdf data. Up to now we do not provide an api to search for names:

- http://cetafidentifiers.biowikifarm.net/wiki/
- https://www.researchgate.net/publication/267864408_Strategies_for_improved_cooperation_and_interoperability_between_infrastructures
- http://cetaf.org/sites/default/files/cetaf-istc_stable_identifiers_poster50x70.pdf
- http://herbal.rbge.info/index.php?uri=http://herbarium.bgbm.org/object/B100068798
- latest catalog (with coordinates and collector): http://herbarium-dev.bgbm.org/object/

BGBM REST:
- Collector (with "%" at the beginning and the end)  http://ww2.bgbm.org/rest/herb/collector/#collectorstring#
- Example: http://ww2.bgbm.org/rest/herb/collector/wallich
- ScientificName (with "%" at the beginning)  http://ww2.bgbm.org/rest/herb/name/#scientificnamestring#
- Example: http://ww2.bgbm.org/rest/herb/name/Eriocaulon%20atratum
- Genus (exact match)  http://ww2.bgbm.org/rest/herb/genus/#genusstring#
- Example: http://ww2.bgbm.org/rest/herb/genus/Eriocaulon
- VIAFID http://ww2.bgbm.org/rest/herb/viafid/#viafid#
- Example http://ww2.bgbm.org/rest/herb/viafid/73914023

NHM's data portal and CKAN docs:
- http://data.nhm.ac.uk/about/download
- http://docs.ckan.org/en/latest/api/index.html

VIAF: Virtual International Authority File
- https://viaf.org/

Query the Naturalis API by collector name:
- http://172.16.45.93:8080/v0/specimen/search/?gatheringEvent.gatheringAgents.fullName=Laegaard,%20S

Query the Naturalis API by full scientific name currently not possible. Workaround (if possible): provide genus and specific epithet: http://api.biodiversitydata.nl/v0/specimen/name-search/?genus=parus&specificEpithet=major

API Suggestion from Joerg for NBA V2: turn list of specimen search results back into a geo map.

####Python script for linking BGBM specimens to Naturalis occurrences by means of coordinates retrieved from Geonames.org

The script can be found in the *geonames* folder. Important: Before it can be used, you will have to create an account on geonames.org, and you need to activate web service access for this account. Then, enter the user name into the script (search for *insertusernamehere*); password is not required.

The script performs the following tasks (a screenshot can be found [here](https://github.com/naturalis/lod-hack/blob/master/geonames/screenshot%20geonames%20script.PNG)):
- The file *catalogBGBMsmall.xml* is parsed. For each record with a locality description and a country code, the method *findGeonames* is invoked. (There are some manipulations to locality and country code first, please have look at the script.)
- The locality term and the country code is used to retrieved geonames. In most cases, this will return several hits.
- From those coordinates, a bounding box is created.
- This bounding box is used for a geospatial search on the Naturalis API (only the number of records are printed by the script). If the bounding box had been constructed before, it will be skipped, since it would result in an identical request.