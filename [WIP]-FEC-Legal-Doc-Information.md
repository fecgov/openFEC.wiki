These are the information for FEC seven legal documents
| No | Name | ElasticSearch Index | Document Type (ElasticSearch type) | Case Type | DB Schema | Refresh Schedule |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Advisory opinions | docs | advisory_opinions | -- | aouser | 1)changed/5min; 2)1amGMT/Sun; 3)changed/1amGMT/daily excepted Sun. |
| 2 | Current MUR | docs | murs | MUR | fecmur | modified/5min |
| 3 | Administrative fines | docs | admin_fines | AF | fecmur | modified/5min |
| 4 | Alternative dispute resolution | docs | adrs | ADR | fecmur | modified/5min |
| 5 | statutes | docs | statutes | -- | -- | http://uscode.house.gov |
| 6 | regulations | docs | regulations | -- | fec-eregs-db-rdn | yearly |
| 7 | Archived MUR | archived_murs | arc_murs | -- | mur_arch | -- |


## ElasticSearch Index / Aliases
| Aliases | Index |
| --- | --- |
| docs_index | docs |
| docs_search | docs |
| archived_murs_index | archived_murs |
| docs_search | archived_murs |


    