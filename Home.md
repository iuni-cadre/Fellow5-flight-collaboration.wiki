# MAG data and Schema
Microsoft's official schema: https://docs.microsoft.com/en-us/academic-services/graph/reference-data-schema#papers

MAG unique affiliation yearly summary table (based on MAG-2020-09-01):
- /N/project/iuni_cadre/Adam/MAGinsititutionYear.csv

The paper filtering criteria include: year 1989-2017, journal, conference and book chapters, one instance of publication per "publication family". The column schema is as follows:

| Column|Description|
|----------------------	|-------------------------------------------------------------------------------------------------------------------------------------------|
| AffiliationId       	| MAG unique affiliation IDs |
| Year       	        | Year of the published items |
| displayName     	| MAG affiliation DisplayName |
| normalizedName     	| MAG affiliation NormalizedName |
| wiki                  | MAG affiliation wikipedia link |
| paperTotal            | MAG affiliation paper count inside filtered MAG |
| citationTotal         | MAG affiliation citation count in all of MAG |
| estimatedCitationTotal| MAG affiliation citation count in raw text (beyond MAG) |
| Iso3166Code       	| MAG Iso3166Code for recorresponding MAG affiliation |
| Latitude       	| MAG Latitude for recorresponding MAG affiliation |
| Longitude       	| MAG Longitude for recorresponding MAG affiliation |
| GRIDid         	| GRIDids for recorresponding MAG affiliation |
| paperTotalInt         | MAG affiliation paper (more than 2 authors with different Iso3166Code) count in filtered MAG |
| citationTotalInt      | MAG affiliation citation (more than 2 authors with different Iso3166Code) count in all of MAG |
| estimatedCitationTotalInt | MAG affiliation citation (more than 2 authors with different Iso3166Code) count in raw text (beyond MAG) |

MAG unique affiliation yearly collaboration table (based on MAG-2020-09-01):
- /N/project/iuni_cadre/Adam/MAGinsititutionPair.csv

| Column|Description|
|----------------------	|-------------------------------------------------------------------------------------------------------------------------------------------|
| Affiliation[0]       	| MAG unique affiliation IDs (refer to the summary table) |
| Affiliation[1]        | MAG unique affiliation IDs (refer to the summary table) |
| Year           	| Year of the published items counted |
| paperCount           	| Number of unique MAG paper between the affiliations in the given year |

MAG unique affiliation citation table for year 1989 (citation window 1989-1992) and year 2014 (citation window 2014-2017) (based on MAG-2020-09-01):
- /N/project/iuni_cadre/Adam/MAGinsititutionCitation1989.csv
- /N/project/iuni_cadre/Adam/MAGinsititutionCitation1989self.csv (self citations only, defined as identical affiliation list)

- /N/project/iuni_cadre/Adam/MAGinsititutionCitation2017.csv
- /N/project/iuni_cadre/Adam/MAGinsititutionCitation1989self.csv (self citations only, defined as identical affiliation list)

| Column|Description|
|----------------------	|-------------------------------------------------------------------------------------------------------------------------------------------|
| citedAffiliationId   	| MAG unique affiliation IDs of the cited paper (refer to the summary table) |
| citingAffiliationId   | MAG unique affiliation IDs of the citing paper (refer to the summary table) |
| citationCount         | Number of unique MAG paper cited between the affiliations |

MAG papers yearly count table (based on MAG-2020-09-01):
- /N/project/iuni_cadre/Adam/paperIntCollabYear.csv (Many mag paper have no affiliation data thus paperTotal > paperTotalInt+paperTotalDomestic) 

| Column|Description|
|----------------------	|-------------------------------------------------------------------------------------------------------------------------------------------|
| Year      	    | Year of the published items counted |
| paperTotal        | Count of MAG unique paper IDs (after removal of duplicate records in the same paper family) |
| paperTotalInt     | Count of MAG unique paper IDs between the affiliations in different countries |
| paperTotalDomestic| Count of MAG unique paper IDs between the affiliations in the same countries  |

# Web of Science institutions data
https://github.com/iuni-cadre/Fellow5-flight-collaboration/blob/master/WoSinstEnhanced.csv

There are 5805 total unique institutions identified by WoS, ordered by their number of appearances (each institution could have more than 1 appearance in a paper). You can further filter down the number for geo-coding purposes. I chose enhanced institutions with more than 2k appearances because large research bodies like Max Planck Society appear as different entities and individual locations often have less than 5k appearances. The situation varies, however, Polish Academy of Sciences appear as a single entity with 50k+ appearances.

I also compared with our previous approach, where only city+state+country combinations are considered. There are 524170 unique cities compared to 968957 unique institutions. When filtered by at least 2k appearances, there are 3790 cities compared to 5805 institutions. It seems the numbers are of the same orders of magnitude and we could go either way. Let me know if you want the city information for geo-coding.


