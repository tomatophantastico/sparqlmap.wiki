The JAVA part of the system is managed by gradle, so after checking out you can start SparqlMap with:
```
gradle bootRun -Pargs="--action=WEB --ds.type=ACCESS --ds.url=../sparqlmap-test/src/main/resources/mappingtest/pfarrerbuch/pfarrerbuch-access.accdb"
```