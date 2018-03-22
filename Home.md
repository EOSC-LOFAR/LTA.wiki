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
- Sloan digital sky survey (SDSS): http://www.sdss.org
- Mikulski Archive for Space Telescopes (MAST): https://archive.stsci.edu/
- Herschel Science Archive: http://archives.esac.esa.int/hsa/whsa/
- [IVOA Ontology of Astronomical Object Types](http://www.ivoa.net/documents/Notes/AstrObjectOntology/) in [OWL](http://wiki.ivoa.net/internal/IVOA/IvoaSemantics/ObjectTypes_1.500.owl)
- [ADQL](http://cdsportal.u-strasbg.fr/adqltuto/) SQL-like query language

TODO
====
- LOFAR LTA data access
  - [web interface](https://lta.lofar.eu/)
  - [web service](https://lta-dbview.lofar.eu/DbView)
- see the LOFAR LTA metadata example files + XML schema in the shared project folder (Google Drive)
- understand what type of data incl. associated metadata, formats etc. are used and how the data(sets) are structured (e.g. _catalog->dataset->distribution_ for use of the [FAIR Data Point](https://www.research-software.nl/software/fairdatapoint) metadata service)
- identify which tables in [LOFAR DBView](https://lta-dbview.lofar.eu/DbView) schema are relevant for the "semantification" step (RDB->RDF)
- identify relevant vocabularies and ontologies (e.g. DCMI, DCAT, IVOA Ontology)
- cross-check if the LOFAR metadata in the DB/SQL dump is consistent with metadata in the measurements sets
- potential list of Linked/FAIR Data tools and services:
  - [Virtuoso Universal Server](https://virtuoso.openlinksw.com/) ([example](http://104.155.86.200/fct/) instance)
  - [FAIR Data Point](https://www.research-software.nl/software/fairdatapoint) ([example](http://fdp.biotools.nl:8080/) instance)
  - [grlc](https://www.research-software.nl/software/grlc) WebAPI
  - [OpenRefine](https://github.com/OpenRefine)
  - [EUDAT](https://eudat.eu/) [B2SAFE](https://userinfo.surfsara.nl/systems/b2safe)
  - [EPIC PID](https://userinfo.surfsara.nl/systems/epic-pid)
  - [Zenodo](https://zenodo.org/)

References
==========
Wilkinson et al. (2016) The FAIR Guiding Principles for scientific data management and stewardship, Scientific Data, 3. doi: [10.1038/sdata.2016.18](https://doi.org/10.1038/sdata.2016.18)

Wilkinson et al. (2017) Interoperability and FAIRness through a Novel Combination of Web Technologies. PeerJ Computer Science, 3. doi: [10.7717/peerj-cs.110](https://doi.org/10.7717/peerj-cs.110)

Mons et al. (2018) Cloudy, increasingly FAIR; revisiting the FAIR Data guiding principles for the European Open Science Cloud. Information Services and Use, 37, 49-56. doi: [10.3233/ISU-170824](https://doi.org/10.3233/ISU-170824)