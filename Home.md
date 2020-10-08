# Data
- /N/project/iuni_cadre/Adam/MAGinsititutionMAGyear.csv

| Column|Description|
|----------------------	|-------------------------------------------------------------------------------------------------------------------------------------------|
| AffiliationId       	| MAG unique affiliation IDs |
| Year       	| Year of the published items |
| affiliationNames     	| MAG affiliationNames |
| GRIDids       	| GRIDids for recorresponding MAG affiliation, delaminated list|
| SSdois         	| doi from Semantic Scholar, might have multiple matches|
| SSauthorNameList     	| Semantic Scholar author names, delaminated list|
| SSauthorIDList        | Semantic Scholar author ids, ordered, , delaminated list|
| SSrefList        	| Semantic Scholar references |
| ID_researcher       	| Ground truth author id from Vincent's data ,delaminated list |        
| Author_name       	| Author names from Vincent's data, delaminated list |  
| Author_order       	| Author orders from Vincent's data, (matched with ID_researcher, Author_name,  might have missing authors for each paper), delaminated list |  



# Database
- data/wos-citation.db
   - table name: data
      - columns: citing (WoS UID), cited (WoS UID)
- [data/wos-author-name-disambiguation-data.db](https://github.com/iuni-cadre/WoS-disambiguation/wiki/SQL-database-for-author-name-disambiguation)

# Web of Science Schema
https://github.com/iuni-cadre/DataPipelineAndProvenanceForCADRE/blob/master/wosParseYan/WOS_TabDelimitedFields.csv
