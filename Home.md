# Inventory of tools and data formats

This is an overview of useful data-related software that were/are used in the projects at the [Netherlands eScience Center](https://esciencecenter.nl).

| Software | I/O formats | API | Description | Projects | Engineers |
|----------|-------------|-----|-------------|----------|-----------|
| [OpenRefine](https://github.com/OpenRefine/OpenRefine) | CSV, RDF | [GREL](https://github.com/OpenRefine/OpenRefine/wiki/General-Refine-Expression-Language) | Data cleaning & munging | ODEX4all, candYgene, EOSCpilot-LOFAR | Arnold, Valentina |
| [Virtuoso Universal Server (OSE)](http://vos.openlinksw.com/owiki/wiki/VOS/) | CSV, XML, JSON, RDF(S), OWL | PL/SQL, SPARQL |Object-relational DB, RDF Quad Store | ODEX4all, candYgene, HADRIANUS, EOSCpilot-LOFAR, GTCG | Arnold |
| [RDF4J Server](https://rdf4j.org/documentation/tools/server-workbench/) | RDF(S), OWL | JAVA API, REST API, SPARQL | RDF store | LINNAE | Arnold |
| [Neo4j](https://neo4j.com/) | CSV | Cypher | Graph DB | GTCG | Arnold |
| [SQLite](https://sqlite.org/) | CSV, [GFF](https://github.com/The-Sequence-Ontology/Specifications/blob/master/gff3.md) | SQL | (embedded) Relational DB | candYgene, eMetabolomics, 3D-e-Chem | Arnold, Stefan |
| [Apache Solr](http://lucene.apache.org/solr/) | TXT, XML | [Solr client APIs](http://lucene.apache.org/solr/guide/7_7/client-api-lineup.html#client-api-lineup) (RESTful) | full-text search platform | candYgene | Arnold |
| [SIGA.py](https://github.com/candYgene/siga) | GFF->SQLite DB->RDF | Python | Command-line tool to transform (semantify) genome annotations | ODEX4all, candYgene | Arnold |
| SAM/VCF/BCFtools |[BAM, VCF, BCF](https://samtools.github.io/hts-specs/)||Command-line tools for genomics|GTCG|Arnold
| [grlc](https://github.com/CLARIAH/grlc) | SPARQL | Python | Generates Web API from SPARQL queries | DIVE+, candYgene| Carlos, Arnold |
| [PostgreSQL](https://www.postgresql.org/) + [PostGIS](https://postgis.net/) | CSV | Postgresql API | Relational database with geopspatial extension | eEcology | Stefan | 
| [THREDDS data server](https://www.unidata.ucar.edu/software/thredds/current/tds/) | NetCDF | OpenDAP, WMS, HTTP | Remote access for NetCDF files | eWatercycle II | Stefan
| [era5cli](https://github.com/eWaterCycle/era5cli) |NetCDF, GRIB | Python | Command-line interface to Copernicus Data Store | eWatercycle II | Team Beta |
| SQLAlchemy | | | | | |

TODO