Useful links
============
- [LOFAR Long-Term Archive](https://www.astron.nl/radio-observatory/system-capabilities/depth-technical-information/lofar-data-archive/lofar-data-arch) (LTA)
  - [web interface](https://lta.lofar.eu/)
  - [web service](https://lta-dbview.lofar.eu/DbView)
  - [Python API](https://www.astron.nl/lofarwiki/doku.php?id=public:lta_tricks) ([Astro-WISE](http://www.astro-wise.org/))
- List of [papers](http://www.astron.nl/radio-observatory/lofar-science/lofar-papers/lofar-papers) referencing LOFAR data (via the [SAO/NASA Astrophysics Data System](https://ui.adsabs.harvard.edu/))

- Physics/astronomy-related data standards, controlled vocabs, ontologies etc.
  - [IVOA](http://www.ivoa.net/): [Docs & standards](http://www.ivoa.net/documents/) | [Semantics Working Group](http://wiki.ivoa.net/twiki/bin/view/IVOA/IvoaSemantics)
  - IVOA vocabularies: [Description](http://www.ivoa.net/documents/REC/Semantics/Vocabularies-20091007.html) | [Download](http://www.ivoa.net/rdf/Vocabularies/)
     - [UCD](http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf) (Unified Content Descriptors vocabulary for describing astronomical data quantities)
     - [IVOAT](http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf) Thesaurus
     - [AAkeys](http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/AAkeys/AAkeys.rdf)
  - [Ontology of Astronomical Object Types](http://www.ivoa.net/documents/Notes/AstrObjectOntology/)
  - [Astronomy/Science ontologies](https://www.astro.umd.edu/~eshaya/astro-onto/)
  - [Ontology of units of Measure](https://github.com/HajoRijgersberg/OM) (OM)
  - [QUDT Ontologies](http://www.qudt.org/) for units of measure, quantity kind, dimensions and data types
  - Flexible Image Transport System ([FITS](https://fits.gsfc.nasa.gov/)) data format
  - [LOFAR MeasurementSet](https://www.astron.nl/lofarwiki/lib/exe/fetch.php?media=public:documents:ms2_description_for_lofar_2.08.01.pdf)

- example catalogs:
  - Sloan digital sky survey (SDSS): http://www.sdss.org
  - Mikulski Archive for Space Telescopes (MAST): https://archive.stsci.edu/
  - Herschel Science Archive: http://archives.esac.esa.int/hsa/whsa/

- FAIR/Liked Data tools, standards and services:
   - [FAIR Data Guiding Principles](https://www.dtls.nl/fair-data/fair-principles-explained/)
   - [Linked Data](https://www.w3.org/standards/semanticweb/data) approach
   - W3C [RDB2RDF](https://www.w3.org/2001/sw/rdb2rdf/) recommendations
  - [Virtuoso Universal Server](https://virtuoso.openlinksw.com/) (incl. [R2RML](http://vos.openlinksw.com/owiki/wiki/VOS/VirtR2RML) processor)
  - [FAIR Data Point](https://www.research-software.nl/software/fairdatapoint) ([example](http://fdp.biotools.nl:8080/) instance)
  - [Oracle RDF Graph](https://docs.oracle.com/database/121/RDFRM/rdf-views.htm#RDFRM555)
  - [grlc](https://www.research-software.nl/software/grlc) WebAPI
  - [OpenRefine](https://github.com/OpenRefine)
  - [Protege](https://protege.stanford.edu/)
  - [FAIRsharing.org](https://fairsharing.org/collection/IVOA)
  - [EUDAT](https://eudat.eu/) B2x services
     - [B2HANDLE](https://www.eudat.eu/services/userdoc/b2handle), [ePIC PID](http://www.pidconsortium.eu/) service at [SURFsara](https://userinfo.surfsara.nl/systems/epic-pid)
     - [B2SAFE](https://userinfo.surfsara.nl/systems/b2safe) ([-FAIR](https://github.com/jonimoreira/B2SHARE-FAIR))
  - [Zenodo](https://zenodo.org/)
  - [FAIR Metrics](https://github.com/FAIRMetrics/Metrics) ([ALL](http://htmlpreview.github.io/?https://github.com/FAIRMetrics/Metrics/blob/master/ALL.html))
     - [FAIR Metrics Evaluation Results](https://github.com/FAIRMetrics/Metrics/blob/master/Evaluation_Of_Metrics/Supplementary%20Information_%20FM%20Evaluation%20Results.pdf)


TODO
====
1. Get to know your data(sets) and use case.
  - Which data are relevant or subject of this use case? (e.g. see [LOFAR DBView](https://lta-dbview.lofar.eu/DbView))
	- The terms "Epoch, Spectral Window, Pointing, FWHM, Duration" were identified by Astronomy expert Hanno Spreeuw as relevant. In [Ontology](Ontology), columns of the MS were identified as relevant. This lead to the selection of "Observation", "Pointing" and "SubArrayPointing" as the 3 DB tables to analyse.
  - How do you access the (meta)data using which protocols?
  - Which data can (not) be referred to by persistent IDs?
  - In what formats are the data distributed?
  - How are the data structured or organized? (e.g. _catalog->dataset->distribution_ for use of the [FAIR Data Point](https://www.research-software.nl/software/fairdatapoint) metadata service)
  - Is this structure machine-readable? Suggestion: Install the (Python) [FDP](https://github.com/NLeSC/ODEX-FAIRDataPoint/tree/master/fdp-api/python) and try to fill in the config file.
  
2. Make the (meta)data available in a machine-readable and semantically interoperable format(s).
  - Which (domain-specific) vocabularies and/or ontologies are relevant for this use case? (e.g. DCMI, DCAT, VoID, IVOA Ontology)
  - Which terms (or URIs/IRIs) can be used to describe (identify) the data and associated metadata?
  - Transform the relational data into RDF graph ("semantification") and deploy using Linked Data services

Complementary Ideas
====
1. Improve the Search UI
  - Create a bol.com styled faceted search
  - Use an Oracle search interface
    + Application Express: https://apex.oracle.com/en/
    + Secure Enterprise Search: http://www.oracle.com/technetwork/search/oses/ses-twp-10-1-133183.pdf (page 10)
  - ElasticSearch: https://www.elastic.co/products/elasticsearch + https://github.com/appbaseio/dejavu
  - Apache Lucene + Solr: http://lucene.apache.org/solr/
2. Apply IVOA standards and tools
  - The Virtual Observatory (VO) is the vision that astronomical datasets and other resources should work as a seamless whole. Many projects and data centres worldwide are working towards this goal. The International Virtual Observatory Alliance (IVOA) is an organisation that debates and agrees the technical standards that are needed to make the VO possible.
  - Publishing Data into the VO: http://wiki.ivoa.net/twiki/bin/view/IVOA/PublishingInTheVO
  - European VO software: http://www.euro-vo.org/?q=science/software
  - TAP Service (the "Virtuoso" of Astronomy): http://saada.unistra.fr/taphandle/
  - Search tool #1: http://svo.cab.inta-csic.es/docs/index.php?pagename=Projects/Astronomical_Data_Centres/Publishing including ConeSearch
  - Search tool #2: https://github.com/csiro-rds/casda_vo_tools including ConeSearch, TAP etc.
  - Search tool #3: http://ia2.oats.inaf.it/vo-services/vo-dance including ConeSearch, TAP etc.

Ontology-based Database Access
====
See [[Ontology]]/schema mapping page.

References
==========
Wilkinson et al. (2018) A design framework and exemplar metrics for FAIRness, Scientific Data, 5. doi: [10.25504/FAIRsharing.WWI10U](https://doi.org/10.25504/FAIRsharing.WWI10U)

Wilkinson et al. (2016) The FAIR Guiding Principles for scientific data management and stewardship, Scientific Data, 3. doi: [10.1038/sdata.2016.18](https://doi.org/10.1038/sdata.2016.18)

Wilkinson et al. (2017) Interoperability and FAIRness through a Novel Combination of Web Technologies. PeerJ Computer Science, 3. doi: [10.7717/peerj-cs.110](https://doi.org/10.7717/peerj-cs.110)

Mons et al. (2018) Cloudy, increasingly FAIR; revisiting the FAIR Data guiding principles for the European Open Science Cloud. Information Services and Use, 37, 49-56. doi: [10.3233/ISU-170824](https://doi.org/10.3233/ISU-170824)