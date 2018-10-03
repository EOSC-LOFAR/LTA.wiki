## References

The following lists some useful references related to the LOFAR LTA ontology mapping.

 - IVOA: [About](http://ivoa.net/about/index.html) | [Glossary](http://ivoa.net/astronomers/vo_glossary.html) | [Wiki](http://wiki.ivoa.net/twiki/bin/view/IVOA) | [Semantics Working Group](http://wiki.ivoa.net/twiki/bin/view/IVOA/IvoaSemantics)
 - IVOA Vocabulary: [Description](http://www.ivoa.net/documents/latest/Vocabularies.html) | [Detailed](http://www.ivoa.net/documents/REC/Semantics/Vocabularies-20091007.html) | [Download](http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/)
 - LOFAR MeasurementSet: [Description](https://www.astron.nl/lofarwiki/doku.php?id=public:documents:lofar_documents) | [Download](https://www.astron.nl/lofarwiki/lib/exe/fetch.php?media=public:documents:ms2_description_for_lofar_2.08.01.pdf)

## Ontology Mapping

The following lists all catalogues of the LOFAR LTA (currently only the MeasurementSet catalogue).

### MeasurementSet

The following lists all tables of the MeasurementSet catalogue. Per table, all columns names are listed, followed by an indicator showing whether this column is relevant for our objective of finding an ontology mapping. For relevant columns, the related IVOA term(s) including their URIs/IRIs are given.

#### AntennaField Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| coordinateSystem |   | CoordinateSystems <br> coordinateSystem <br> Pos | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rd#CoordinateSystems <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#coordinateSystem <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Pos |
| creationDate |   |   |   |
| isValid |   |   |   |
| latitude |   | Latitude <br> latitude <br> Posbodyrclat | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rd#Latitude <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#latitude <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Posbodyrclat |
| longitude |   | Longitude <br> longitude <br> Posbodyrclong | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rd#Longitude <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#longitude <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Posbodyrclong |
| name |   |   |   |
| number |   |   |   |
| radius |   |   |   |
| timestampEnd |   |   |   |
| timestampStart |   |   |   |
| x |   |   |   |
| y |   |   |   |
| z |   |   |   |

#### ArrayBeam Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| beamNumber |   |   |   |
| channelsPerSubband |   |   |   |
| channelWidth | Yes | Instrbandwidth | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Instrbandwidth |
| dispersionMeasure |   |   |   |
| numberOfSubbands |   |   |   |
| samplingTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| stokesStr |   |   |   |
| subArrayPointingIdentifier |   |   |   |
| subArrayPointingIdentifierName |   |   |   |
| subArrayPointingIdentifierSour |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| creationDate |   |   |   |
| demixing |   |   |   |
| duration |   | Timeduration | www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Timeduration |
| endTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| flagAutoCorrelations |   |   |   |
| frequencyIntegrationStep |   |   |   |
| isValid |   |   |   |
| numberOfCorrelatedDataProducts |   |   |   |
| observationId | Yes | Identification <br> identification <br> Metaid | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Identification <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#identification <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Metaid |
| observationIdSource |   |   |   |
| pipelineName |   |   |   |
| pipelineVersion |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| releaseDate |   |   |   |
| startTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| strategyDescription |   |   |   |
| strategyName |   |   |   |
| timeIntegrationStep |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| length |   |   |   |
| name |   |   |   |
| number |   |   |   |
| units |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| altitude |   | Elevation <br> height <br> Posazalt | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Elevation <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#height <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Posazalt |
| azimuth |   | Azimuth <br> azimuth <br> Posazazi | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Azimuth <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#azimuth <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Posazazi |
| declination |   | Declination <br> Declination <br> Poseqdec | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Declination <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#Declination <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Poseqdec |
| equinox |   | EquinoxPosition <br> equinoxPosition | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#EquinoxPosition <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#equinoxPosition |
| rightAscension |   | RightAscension <br> RightAscension <br> Poseqra | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#RightAscension <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#RightAscension <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Poseqra |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| creationDate |   |   |   |
| dataProductIdentifier |   |   |   |
| dataProductIdentifierName |   |   |   |
| dataProductIdentifierSource |   |   |   |
| dataProductType |   |   |   |
| fileFormat |   |   |   |
| filename |   |   |   |
| globalname |   |   |   |
| isDirty |   |   |   |
| isValid |   |   |   |
| numberOfBeams |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| releaseDate |   |   |   |
| storageWriter |   |   |   |
| storageWriterVersion |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| centerDEC |   |   |   |
| centerRA |   |   |   |
| creation_date |   |   |   |
| heightDEC |   |   |   |
| is_valid |   |   |   |
| llDEC |   |   |   |
| llRA |   |   |   |
| lrDEC |   |   |   |
| lrRA |   |   |   |
| ulDEC |   |   |   |
| ulRA |   |   |   |
| urDEC |   |   |   |
| urRA |   |   |   |
| widthRA |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| creationDate |   |   |   |
| demixing |   |   |   |
| duration |   | Timeduration | www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Timeduration |
| endTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| flagAutoCorrelations |   |   |   |
| frequencyIntegrationStep |   |   |   |
| isValid |   |   |   |
| numberOfCorrelatedDataProducts |   |   |   |
| numberOfInstrumentModels |   |   |   |
| observationId | Yes | Identification <br> identification <br> Metaid | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Identification <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#identification <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Metaid |
| observationIdSource |   |   |   |
| pipelineName |   |   |   |
| pipelineVersion |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| releaseDate |   |   |   |
| skyModelDatabase |   |   |   |
| startTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| strategyDescription |   |   |   |
| strategyName |   |   |   |
| timeIntegrationStep |   |   |   |

#### CoherentStokes Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| channelsPerSubband |   |   |   |
| channelWidth | Yes | Instrbandwidth | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Instrbandwidth |
| frequencyDownsamplingFactor |   |   |   |
| numberOfCollapsedChannels |   |   |   |
| numberOfStations |   |   |   |
| processingType |   |   |   |
| rawSamplingTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| samplingTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| stokesStr |   |   |   |
| timeDownsamplingFactor |   |   |   |

#### CoherentStokesBeam Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| beamNumber |   |   |   |
| channelsPerSubband |   |   |   |
| channelWidth | Yes | Instrbandwidth | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Instrbandwidth |
| dispersionMeasure |   |   |   |
| numberOfSubbands |   |   |   |
| samplingTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| stokesStr |   |   |   |
| subArrayPointingIdentifier |   |   |   |
| subArrayPointingIdentifierName |   |   |   |
| subArrayPointingIdentifierSour |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| content |   |   |   |
| creation_date |   |   |   |
| db_object_type |   |   |   |
| username |   |   |   |

#### CorrelatedDataProduct Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| centralFrequency |   |   |   |
| channelsPerSubband |   |   |   |
| channelWidth | Yes | Instrbandwidth | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Instrbandwidth |
| creationDate |   |   |   |
| dataProductIdentifier |   |   |   |
| dataProductIdentifierName |   |   |   |
| dataProductIdentifierSource |   |   |   |
| dataProductType |   |   |   |
| duration |   | Timeduration | www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Timeduration |
| endTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| fileFormat |   |   |   |
| filename |   |   |   |
| globalname |   |   |   |
| integrationInterval |   |   |   |
| isDirty |   |   |   |
| isValid |   |   |   |
| maximumFrequency |   |   |   |
| minimumFrequency |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| releaseDate |   |   |   |
| startTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| stationSubband |   |   |   |
| storageWriter |   |   |   |
| storageWriterVersion |   |   |   |
| subArrayPointingIdentifier |   |   |   |
| subArrayPointingIdentifierName |   |   |   |
| subArrayPointingIdentifierSour |   |   |   |
| subband |   |   |   |

#### Correlator Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| channelsPerSubband |   |   |   |
| channelWidth | Yes | Instrbandwidth | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Instrbandwidth |
| integrationInterval |   |   |   |
| processingType |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| filename |   |   |   |
| globalname |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| creationDate |   |   |   |
| dataProductIdentifier |   |   |   |
| dataProductIdentifierName |   |   |   |
| dataProductIdentifierSource |   |   |   |
| dataProductType |   |   |   |
| fileFormat |   |   |   |
| filename |   |   |   |
| globalname |   |   |   |
| isDirty |   |   |   |
| isValid |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| releaseDate |   |   |   |
| storageWriter |   |   |   |
| storageWriterVersion |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| equinox |   |   |   |
| latitudePole |   |   |   |
| longitudePole |   |   |   |
| PC0_0 |   |   |   |
| PC0_1 |   |   |   |
| PC1_0 |   |   |   |
| PC1_1 |   |   |   |
| projection |   |   |   |
| raDecSystem |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| increment |   |   |   |
| length |   |   |   |
| maximumValue |   |   |   |
| minimumValue |   |   |   |
| name |   |   |   |
| number |   |   |   |
| referencePixel |   |   |   |
| referenceValue |   |   |   |
| units |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| creation_date |   |   |   |
| fileFormat |   |   |   |
| filename |   |   |   |
| filesize |   |   |   |
| hash_adler32 |   |   |   |
| hash_md5 |   |   |   |
| hash_type |   |   |   |
| hash_value |   |   |   |
| isValid |   |   |   |
| location |   |   |   |
| priority |   |   |   |
| protocol |   |   |   |
| URI |   |   |   |
| uriRanking |   |   |   |

#### FlysEye Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| channelsPerSubband |   |   |   |
| channelWidth | Yes | Instrbandwidth | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Instrbandwidth |
| processingType |   |   |   |
| rawSamplingTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| samplingTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| stokesStr |   |   |   |
| timeDownsamplingFactor |   |   |   |

#### FlysEyeBeam Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| beamNumber |   |   |   |
| channelsPerSubband |   |   |   |
| channelWidth | Yes | Instrbandwidth | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Instrbandwidth |
| dispersionMeasure |   |   |   |
| numberOfSubbands |   |   |   |
| samplingTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| stokesStr |   |   |   |
| subArrayPointingIdentifier |   |   |   |
| subArrayPointingIdentifierName |   |   |   |
| subArrayPointingIdentifierSour |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| category |   |   |   |
| creation_date |   |   |   |
| db_object_type |   |   |   |
| description |   |   |   |
| filename |   |   |   |
| filesize |   |   |   |
| globalname |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| latest_query |   |   |   |
| session_id |   |   |   |
| sql |   |   |   |
| table |   |   |   |
| timestamp |   |   |   |
| total_query |   |   |   |
| total_rows |   |   |   |
| total_time |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| hostname |   |   |   |
| ip |   |   |   |
| is_bot |   |   |   |
| mode |   |   |   |
| project |   |   |   |
| request_id |   |   |   |
| session_id |   |   |   |
| timestamp |   |   |   |
| total_seconds |   |   |   |
| url |   |   |   |
| useragent |   |   |   |
| username |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| nr_of_files |   |   |   |
| session_id |   |   |   |
| stage_result |   |   |   |
| total_filesize |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| hostname |   |   |   |
| ip |   |   |   |
| is_bot |   |   |   |
| project |   |   |   |
| request_id |   |   |   |
| session_id |   |   |   |
| timestamp |   |   |   |
| total_seconds |   |   |   |
| url |   |   |   |
| useragent |   |   |   |
| username |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| calibrationStrategy |   |   |   |
| creationDate |   |   |   |
| demixing |   |   |   |
| duration |   | Timeduration | www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Timeduration |
| endTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| frequencyIntegrationStep |   |   |   |
| imagerIntegrationTime |   |   |   |
| imagerStrategy |   |   |   |
| isValid |   |   |   |
| numberOfCorrelatedDataProducts |   |   |   |
| numberOfInstrumentModels |   |   |   |
| numberOfMajorCycles |   |   |   |
| numberOfSkyImages |   |   |   |
| observationId | Yes | Identification <br> identification <br> Metaid | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Identification <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#identification <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Metaid |
| observationIdSource |   |   |   |
| pipelineName |   |   |   |
| pipelineVersion |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| releaseDate |   |   |   |
| skyModelDatabase |   |   |   |
| startTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| strategyDescription |   |   |   |
| strategyName |   |   |   |
| timeIntegrationStep |   |   |   |

#### IncoherentStokes Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| channelsPerSubband |   |   |   |
| channelWidth | Yes | Instrbandwidth | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Instrbandwidth |
| frequencyDownsamplingFactor |   |   |   |
| numberOfCollapsedChannels |   |   |   |
| numberOfStations |   |   |   |
| processingType |   |   |   |
| rawSamplingTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| samplingTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| stokesStr |   |   |   |
| timeDownsamplingFactor |   |   |   |

#### IncoherentStokesBeam Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| beamNumber |   |   |   |
| channelsPerSubband |   |   |   |
| channelWidth | Yes | Instrbandwidth | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Instrbandwidth |
| dispersionMeasure |   |   |   |
| numberOfSubbands |   |   |   |
| samplingTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| stokesStr |   |   |   |
| subArrayPointingIdentifier |   |   |   |
| subArrayPointingIdentifierName |   |   |   |
| subArrayPointingIdentifierSour |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| creationDate |   |   |   |
| dataProductIdentifier |   |   |   |
| dataProductIdentifierName |   |   |   |
| dataProductIdentifierSource |   |   |   |
| dataProductType |   |   |   |
| fileFormat |   |   |   |
| filename |   |   |   |
| globalname |   |   |   |
| isDirty |   |   |   |
| isValid |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| releaseDate |   |   |   |
| storageWriter |   |   |   |
| storageWriterVersion |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| length |   |   |   |
| name |   |   |   |
| number |   |   |   |
| units |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| creationDate |   |   |   |
| duration |   | Timeduration | www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Timeduration |
| endTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| isValid |   |   |   |
| observationId | Yes | Identification <br> identification <br> Metaid | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Identification <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#identification <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Metaid |
| observationIdSource |   |   |   |
| pipelineName |   |   |   |
| pipelineVersion |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| releaseDate |   |   |   |
| startTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| strategyDescription |   |   |   |
| strategyName |   |   |   |
| subbandGroupsPerMS |   |   |   |
| subbandsPerSubbandGroup |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| altitude |   | Elevation <br> height <br> Posazalt | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Elevation <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#height <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Posazalt |
| azimuth |   | Azimuth <br> azimuth <br> Posazazi | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Azimuth <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#azimuth <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Posazazi |
| declination |   | Declination <br> Declination <br> Poseqdec | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Declination <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#Declination <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Poseqdec |
| equinox |   | EquinoxPosition <br> equinoxPosition | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#EquinoxPosition <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#equinoxPosition |
| rightAscension |   | RightAscension <br> RightAscension <br> Poseqra | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#RightAscension <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#RightAscension <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Poseqra |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| name |   |   |   |
| value |   |   |   |

#### NonStandard Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| channelsPerSubband |   |   |   |
| channelWidth | Yes | Instrbandwidth | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Instrbandwidth |
| processingType |   |   |   |

#### Observation Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| antennaSet |   |   |   |
| channelsPerSubband |   |   |   |
| channelWidth | Yes | Instrbandwidth | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Instrbandwidth |
| clock |   |   |   |
| creationDate |   |   |   |
| duration |   | Timeduration | www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Timeduration |
| endTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| instrumentFilter |   |   |   |
| isValid |   |   |   |
| nrStationsCore |   |   |   |
| nrStationsInternational |   |   |   |
| nrStationsRemote |   |   |   |
| numberOfBeamFormedDataProducts |   |   |   |
| numberOfBitsPerSample |   |   |   |
| numberOfCorrelatedDataProducts |   |   |   |
| numberOfStations |   |   |   |
| numberOfSubArrayPointings |   |   |   |
| numberOfTransientBufferBoardEv |   |   |   |
| observationDescription |   |   |   |
| observationId | Yes | Identification <br> identification <br> Metaid | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Identification <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#identification <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Metaid |
| observationIdSource |   |   |   |
| observingMode |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| releaseDate |   |   |   |
| startTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| stationSelection |   |   |   |
| strategyDescription |   |   |   |
| strategyName |   |   |   |
| timeSystem |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| comment |   |   |   |
| linecount |   |   |   |
| name |   |   |   |
| value |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| creationDate |   |   |   |
| filename |   |   |   |
| globalname |   |   |   |
| identifier |   |   |   |
| identifierSource |   |   |   |
| numberOfEntries |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| creationDate |   |   |   |
| duration |   | Timeduration | www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Timeduration |
| endTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| isValid |   |   |   |
| observationId | Yes | Identification <br> identification <br> Metaid | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Identification <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#identification <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Metaid |
| observationIdSource |   |   |   |
| pipelineName |   |   |   |
| pipelineVersion |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| releaseDate |   |   |   |
| startTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| strategyDescription |   |   |   |
| strategyName |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| creationDate |   |   |   |
| dataProductIdentifier |   |   |   |
| dataProductIdentifierName |   |   |   |
| dataProductIdentifierSource |   |   |   |
| dataProductType |   |   |   |
| fileFormat |   |   |   |
| filename |   |   |   |
| globalname |   |   |   |
| isDirty |   |   |   |
| isValid |   |   |   |
| numberOfAxes |   |   |   |
| numberOfCoordinates |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| releaseDate |   |   |   |
| storageWriter |   |   |   |
| storageWriterVersion |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| altitude |   | Elevation <br> height <br> Posazalt | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Elevation <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#height <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Posazalt |
| azimuth |   | Azimuth <br> azimuth <br> Posazazi | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Azimuth <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#azimuth <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Posazazi |
| declination |   | Declination <br> Declination <br> Poseqdec | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Declination <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#Declination <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Poseqdec |
| equinox |   | EquinoxPosition <br> equinoxPosition | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#EquinoxPosition <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#equinoxPosition |
| rightAscension |   | RightAscension <br> RightAscension <br> Poseqra | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#RightAscension <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#RightAscension <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Poseqra |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| stokes |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| creationDate |   |   |   |
| duration |   | Timeduration | www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Timeduration |
| endTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| isValid |   |   |   |
| observationId | Yes | Identification <br> identification <br> Metaid | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Identification <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#identification <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Metaid |
| observationIdSource |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| releaseDate |   |   |   |
| startTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| strategyDescription |   |   |   |
| strategyName |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| identifier |   |   |   |
| identifierName |   |   |   |
| identifierSource |   |   |   |
| relationType |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| contactAuthor |   |   |   |
| primaryInvestigator |   |   |   |
| projectCode |   |   |   |
| projectDescription |   |   |   |
| releaseDate |   |   |   |
| telescope |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| creationDate |   |   |   |
| dataProductIdentifier |   |   |   |
| dataProductIdentifierName |   |   |   |
| dataProductIdentifierSource |   |   |   |
| dataProductType |   |   |   |
| dataType |   |   |   |
| fileFormat |   |   |   |
| filename |   |   |   |
| globalname |   |   |   |
| isDirty |   |   |   |
| isValid |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| releaseDate |   |   |   |
| storageWriter |   |   |   |
| storageWriterVersion |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| creationDate |   |   |   |
| dataProductIdentifier |   |   |   |
| dataProductIdentifierName |   |   |   |
| dataProductIdentifierSource |   |   |   |
| dataProductType |   |   |   |
| dataType |   |   |   |
| fileFormat |   |   |   |
| filename |   |   |   |
| globalname |   |   |   |
| isDirty |   |   |   |
| isValid |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| releaseDate |   |   |   |
| storageWriter |   |   |   |
| storageWriterVersion |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| convertRawTo8bit |   |   |   |
| creationDate |   |   |   |
| doSinglePulseAnalysis |   |   |   |
| duration |   | Timeduration | www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Timeduration |
| endTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| isValid |   |   |   |
| observationId | Yes | Identification <br> identification <br> Metaid | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Identification <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#identification <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Metaid |
| observationIdSource |   |   |   |
| pipelineName |   |   |   |
| pipelineVersion |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| pulsarSelection |   |   |   |
| releaseDate |   |   |   |
| runRotationalRAdioTransientsAn |   |   |   |
| skipConvertRawIntoFoldedPSRFIT |   |   |   |
| skipDataFolding |   |   |   |
| skipDynamicSpectrum |   |   |   |
| skipOptimizePulsarProfile |   |   |   |
| skipPreFold |   |   |   |
| skipRFIExcision |   |   |   |
| startTime |   | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| strategyDescription |   |   |   |
| strategyName |   |   |   |
| subintegrationLength |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| processingType |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| creationDate |   |   |   |
| dataProductIdentifier |   |   |   |
| dataProductIdentifierName |   |   |   |
| dataProductIdentifierSource |   |   |   |
| dataProductType |   |   |   |
| fileFormat |   |   |   |
| filename |   |   |   |
| globalname |   |   |   |
| imagerIntegrationTime |   |   |   |
| isDirty |   |   |   |
| isValid |   |   |   |
| locationFrame |   |   |   |
| numberOfAxes |   |   |   |
| numberOfCoordinates |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| releaseDate |   |   |   |
| restoringBeamMajor |   |   |   |
| restoringBeamMinor |   |   |   |
| rmsNoise |   |   |   |
| storageWriter |   |   |   |
| storageWriterVersion |   |   |   |
| timeFrame |   |   |   |

#### ??? Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| creationDate |   |   |   |
| dataProductIdentifier |   |   |   |
| dataProductIdentifierName |   |   |   |
| dataProductIdentifierSource |   |   |   |
| dataProductType |   |   |   |
| fileFormat |   |   |   |
| filename |   |   |   |
| globalname |   |   |   |
| isDirty |   |   |   |
| isValid |   |   |   |
| processIdentifier |   |   |   |
| processIdentifierName |   |   |   |
| processIdentifierSource |   |   |   |
| releaseDate |   |   |   |
| storageWriter |   |   |   |
| storageWriterVersion
