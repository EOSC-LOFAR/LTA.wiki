LOFAR archive
=============
- website: https://lta.lofar.eu

How to get access
-----------------
- create account, create affiliation -> follow instructions at login button
    + after creating account we cannot login: Could not login user to database http://db.lofar.target.nl
    + cannot change the password (username or password is not valid message)
- After reading the wiki, access needs to be granted by Science operations and support. This is not clear by following the login instructions
- We cannot find contact information in the contact list we find from following the wiki. We do find an adress using google.
- e-mail send to gain access / approve accounts

Observations when using the archive
-----------------------------------
- when using the search functionality on the lofar lta (https://lta.lofar.eu/Lofar?product=Simple&mode=query_page_object), if we put a location (ra/dec) it returns no results.

Useful links
============
- LOFAR LTA data access
  - [web interface](https://lta.lofar.eu/)
  - [web service](https://lta-dbview.lofar.eu/DbView)
  - [Python API](https://www.astron.nl/lofarwiki/doku.php?id=public:lta_tricks)
- IVOA
  - intro to [VO concepts](http://www.ivoa.net/deployers/intro_to_vo_concepts.html)
  - [VO applications](http://www.ivoa.net/astronomers/applications.html)
  - [IVOA Ontology of Astronomical Object Types](http://www.ivoa.net/documents/Notes/AstrObjectOntology/) in [OWL](http://wiki.ivoa.net/internal/IVOA/IvoaSemantics/ObjectTypes_1.500.owl)
  - IVOA Ontology of Instruments: [OWL](https://www.astro.umd.edu/~eshaya/astro-onto/)
  - IVOA standards: http://www.ivoa.net/documents/latest/ConeSearch.html and http://www.ivoa.net/documents/Notes/IVOAArchitecture/20101123/IVOAArchitecture-1.0-20101123.pdf
- example catalogs:
  - Sloan digital sky survey (SDSS): http://www.sdss.org
  - Mikulski Archive for Space Telescopes (MAST): https://archive.stsci.edu/
  - Herschel Science Archive: http://archives.esac.esa.int/hsa/whsa/

- potential Linked/FAIR Data tools and services:
  - [Virtuoso Universal Server](https://virtuoso.openlinksw.com/) ([example](http://104.155.86.200/fct/) instance)
  - [FAIR Data Point](https://www.research-software.nl/software/fairdatapoint) ([example](http://fdp.biotools.nl:8080/) instance)
  - [grlc](https://www.research-software.nl/software/grlc) WebAPI
  - [OpenRefine](https://github.com/OpenRefine)
  - [EUDAT](https://eudat.eu/) [B2SAFE](https://userinfo.surfsara.nl/systems/b2safe)
  - [EPIC PID](https://userinfo.surfsara.nl/systems/epic-pid)
  - [Zenodo](https://zenodo.org/)

TODO
====
1. Get to know your data(sets) and use case.
  - Which data are relevant or subject of this use case? (e.g. see [LOFAR DBView](https://lta-dbview.lofar.eu/DbView))
  - How do you access the (meta)data using which protocols?
  - Which data can (not) be referred to by persistent IDs?
  - In what formats are the data distributed?
  - How are the data structured or organized? (e.g. _catalog->dataset->distribution_ for use of the [FAIR Data Point](https://www.research-software.nl/software/fairdatapoint) metadata service)
  - Is this structure machine-readable? Suggestion: Install the (Python) [FDP](https://github.com/NLeSC/ODEX-FAIRDataPoint/tree/master/fdp-api/python) and try to fill in the config file.
  
2. Make the (meta)data available in a machine-readable and semantically interoperable format(s).
  - Which domain-specific vocabularies and/or ontologies are relevant for this use case? (e.g. DCMI, DCAT, IVOA Ontology)
  - Which terms (or URIs/IRIs) can be used to describe (identify) the data and associated metadata?
  - "Semantify" the (meta)data i.e. transform into RDF and make these available through services.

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

Ontology-Schema Mapping
====
| LOFAR term | IVOA term | IVOA url |
|---|---|---|
| Ms_Version |   |   |<> Comment: MeasurementSet catalogue | Main table
| Lofar_Version |   |   |
| Time | time / epoch | http://www.astro.umd.edu/~eshaya/astro-onto/owl/IVOAO.owl#time / http://www.astro.umd.edu/~eshaya/astro-onto/owl/IVOAO.owl#standardEpoch |
| Antenna1 |   |   |
| Antenna2 |   |   |
| Feed1 |   |   |
| Feed2 |   |   |
| Data_Desc_Id |   |   |
| Processor_Id |   |   |
| Field_Id |   |   |
| Uvw |   |   |
| Interval | dateInterval | http://www.astro.umd.edu/~eshaya/astro-onto/owl/IVOAO.owl#dateInterval |
| Exposure | integrationTime | http://www.astro.umd.edu/~eshaya/astro-onto/owl/instruments.owl#integrationTime |
| Time_Centroid |   |   |
| Scan_Number |   |   |
| Array_Id |   |   |
| Observation_Id |   |   |
| State_Id |   |   |
| Data |   |   |
| Corrected_Data |   |   |
| Model_Data |   |   |
| Video_Point |   |   |
| Sigma |   |   |
| Weight |   |   |
| Weight_Spectrum |   |   |
| Flag |   |   |
| Flag_Category |   |   |
| Flag_Row |   |   |
| Lofar_Full_Res_Flag |   |   |
| Name |   |   |<> Comment: MeasurementSet catalogue | Antenna table
| Lofar_station_id |   |   |
| Type |   |   |
| Mount |   |   |
| Position |   |   |
| Offset |   |   |
| Dish_diameter |   |   |
| Lofar_phase_reference |   |   |
| Flag_row |   |   |
| Num_chan |   |   |
| Name |   |   |<> Comment: MeasurementSet catalogue | Spectral_Window table
| Ref_frequency |   |   |
| Chan_freq |   |   |
| Chan_width |   |   |
| Meas_freq_ref |   |   |
| Effective_bw |   |   |
| Resolution |   |   |
| Total_bandwidth |   |   |
| Net_sideband |   |   |
| If_conv_chain |   |   |
| Freq_group |   |   |
| Freq_group_name |   |   |
| Flag_row |   |   |

References
==========
Wilkinson et al. (2016) The FAIR Guiding Principles for scientific data management and stewardship, Scientific Data, 3. doi: [10.1038/sdata.2016.18](https://doi.org/10.1038/sdata.2016.18)

Wilkinson et al. (2017) Interoperability and FAIRness through a Novel Combination of Web Technologies. PeerJ Computer Science, 3. doi: [10.7717/peerj-cs.110](https://doi.org/10.7717/peerj-cs.110)

Mons et al. (2018) Cloudy, increasingly FAIR; revisiting the FAIR Data guiding principles for the European Open Science Cloud. Information Services and Use, 37, 49-56. doi: [10.3233/ISU-170824](https://doi.org/10.3233/ISU-170824)