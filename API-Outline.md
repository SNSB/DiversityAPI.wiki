## Authentication API

Use OAUTH2 to obtain an authentication token.

## Collection API

The Collection API uses bearer token authentication.

**Available Collection Servers**  
GET /api/collection/

**Projects**  
GET /api/collection/{collectionID}/project

**The following operations use the prefix:**  
_/api/collection/{collectionID}/project/{projectID}_  

### Taxon Lists
- Lists  
  GET /taxa/ 
- Taxon Names  
  GET /taxa/{listID}

### Vocabulary

### Field Data
**Event Series**  
POST /series/  
GET /series/?q=\<querystring\>[&page=<#page>]  
GET|POST /series/{seriesID}/localisation  
GET /series/{seriesID}  
GET /series/{seriesID}/events  
GET /series/none/events  

**Events**  
POST /event/  
GET /event/?q=\<querystring\>[&page=<#page>]  
GET /event/{eventID}  
GET /event/{eventID}/specimen  
POST /event/{eventID}/multimedia  

**Specimen**
POST /specimen/  
GET /specimen/{specimenID}  
GET /specimen/{specimenID}/identification  
POST /specimen/{specimenID}/multimedia  

**Identifications**  
POST /identification  
GET /identification/{identificationID}  
GET /identification/{identificationID}/subidentification  
POST /identification/{identificationID}/multimedia  