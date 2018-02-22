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
- understand I/O data incl. associated metadata and granularity (e.g. a hierarchy of catalog->dataset->distribution (FITS, HDF5 formats))
- LOFAR LTA data accessibility:
  [web front-end](https://lta.lofar.eu/)
  [XML-based web service](https://lta-dbview.lofar.eu/DbView)
- LOFAR LTA metadata example files + XML schema in the shared project folder (Google Drive)
- [LOFAR DBView Web Service](https://lta-dbview.lofar.eu/DbView)
  - identify relevant tables/columns in db schema for the "RDF/semantification" step
- cross-check if the LOFAR metadata in the DB/SQL dump is consistent with metadata in the measurements sets
- FAIR-related tools:  Virtuoso Universal Server, FAIR Data Point metadata service, OpenRefine

IDEA
====
- links to Story Telling project - storing/recalling queries and results sets via URLs
