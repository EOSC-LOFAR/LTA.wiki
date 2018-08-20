### LOFAR LTA DBView

| service | URL |
|---------|-----|
| FAIR Data Point | http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8080/ |
| Virtuoso SPARQL Endpoint | http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/sparql |
| Virtuoso Faceted Browser | http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/fct |

RDF graph IRI: `https://lta-dbview.lofar.eu/`

Example SPARQL query: `SELECT * FROM <https://lta-dbview.lofar.eu/> WHERE {?s ?p ?o}`

See the query results [here](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/sparql?default-graph-uri=&query=select+*+from+%3Chttps%3A%2F%2Flta-dbview.lofar.eu%2F%3E+where+%7B%3Fs+%3Fp+%3Fo%7D&should-sponge=&format=text%2Fx-html%2Btr&timeout=0&debug=on) (RDF triples) or browse through the triples [here](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2Ffdp.lofarpipelines-astron.surf-hosted.nl%3A8890%2Fobservation%2F106090) using the Faceted Browser.

In addition, one can view the FAIR Data Point RDF-based metadata hierarchy in the Faceted Browser:

[FDP](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2F0.0.0.0%3A8080%2Ffdp) -> [Catalog](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2F0.0.0.0%3A8080%2Fcatalog%2Fastron-01) -> [Dataset](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2F0.0.0.0%3A8080%2Fdataset%2Flofar-lta-dbview) -> [Distribution](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2F0.0.0.0%3A8080%2Fdistribution%2Flofar-lta-dbview-sparql)

---
Observations:
https://lta.lofar.eu/Lofar?mode=query_result_page&latest=1&product=Observation
-> [CorrelatedDataProduct](https://lta.lofar.eu/Lofar?project=ALL&mode=query_result_page&observation_object_id=E2296CC429E66B19E043C616A9C3577B&product=CorrelatedDataProduct) -> LTA: `srm://srm.grid.sara.nl:8443/pnfs/grid.sara.nl/data/lofar/ops/projects/lc0_032/165305/L165305_SAP000_SB095_uv.MS_311f5dad.tar`
