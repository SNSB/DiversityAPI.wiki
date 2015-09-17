## Collection API
- Available Collection Servers  
  GET /api/collection/

**The following Collection operations use the prefix:**  
_/api/collection/{collectionID}_  
where _{collectionID}_ is an integer id or one of the special identifiers for public collection data:  
**publictaxa** - for the public taxon lists  
**terms** - for the scientific terms data

### Taxon Lists
- Lists  
  GET /taxa/ 
- Taxon Names  
  GET /taxa/{listID}

### Vocabulary