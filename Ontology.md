## References

The following lists some useful references related to the LOFAR LTA ontology mapping.

 - IVOA: [About](http://ivoa.net/about/index.html) | [Glossary](http://ivoa.net/astronomers/vo_glossary.html) | [Wiki](http://wiki.ivoa.net/twiki/bin/view/IVOA) | [Semantics Working Group](http://wiki.ivoa.net/twiki/bin/view/IVOA/IvoaSemantics)
 - IVOA Vocabulary: [Description](http://www.ivoa.net/documents/latest/Vocabularies.html) | [Detailed](http://www.ivoa.net/documents/REC/Semantics/Vocabularies-20091007.html) | [Download](http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/)
 - LOFAR MeasurementSet: [Description](https://www.astron.nl/lofarwiki/doku.php?id=public:documents:lofar_documents) | [Download](https://www.astron.nl/lofarwiki/lib/exe/fetch.php?media=public:documents:ms2_description_for_lofar_2.08.01.pdf)

## Ontology Mapping

The following lists all catalogues of the LOFAR LTA (currently only the MeasurementSet catalogue).

### MeasurementSet

The following lists all tables of the MeasurementSet catalogue. Per table, all columns names are listed, followed by an indicator showing whether this column is relevant for our objective of finding an ontology mapping. For relevant columns, the related IVOA term(s) including their URIs/IRIs are given.

#### Main Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| Ms_Version | No |   |   |
| Lofar_Version | No |   |   |
| Time | Yes | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| Antenna1 | ? |   |   |
| Antenna2 | ? |   |   |
| Feed1 | ? |   |   |
| Feed2 | ? |   |   |
| Data_Desc_Id | ? |   |   |
| Processor_Id | ? |   |   |
| Field_Id | ? |   |   |
| Uvw | ? |   |   |
| Interval | ? |   |   |
| Exposure | Yes | IntegrationTime <br> integrationTime <br> Obsexposure | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#IntegrationTime <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#integrationTime <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Obsexposure |
| Time_Centroid | ? |   |   |
| Scan_Number | ? |   |   |
| Array_Id | ? |   |   |
| Observation_Id | ? |   |   |
| State_Id | ? |   |   |
| Data | ? |   |   |
| Corrected_Data | ? |   |   |
| Model_Data | ? |   |   |
| Video_Point | ? |   |   |
| Sigma | ? |   |   |
| Weight | ? |   |   |
| Weight_Spectrum | ? |   |   |
| Flag | ? |   |   |
| Flag_Category | ? |   |   |
| Flag_Row | ? |   |   |
| Lofar_Full_Res_Flag | ? |   |   |

#### Antenna Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| Name | ? |   |   |
| Lofar_station_id | ? |   |   |
| Type | ? |   |   |
| Mount | ? |   |   |
| Position | ? | Orientation <br> position | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Orientation <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#position |
| Offset | ? |   |   |
| Dish_diameter | ? |   |   |
| Lofar_phase_reference | ? |   |   |
| Flag_row | ? |   |   |
| Num_chan | ? |   |   |

#### Data_description Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| Columns | ? |   |   |

#### Feed Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| Columns | ? |   |   |

#### Field Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| Columns | ? |   |   |

#### Observation Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| Columns | ? |   |   |

#### Pointing Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| Columns | ? |   |   |

#### Polarization Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| Columns | ? |   |   |

#### Processor Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| Columns | ? |   |   |

#### Source Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| Columns | ? |   |   |

#### Spectral_Window Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| Name | ? |   |   |
| Ref_frequency | ? |   |   |
| Chan_freq | ? | Frequency <br> frequency <br> Emfreq | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Frequency <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#frequency <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Emfreq |
| Chan_width | ? |Instrbandwidth | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Instrbandwidth |
| Meas_freq_ref | ? |   |   |
| Effective_bw | ? |   |   |
| Resolution | ? |   |   |
| Total_bandwidth | ? |   |   |
| Net_sideband | ? |   |   |
| If_conv_chain | ? |   |   |
| Freq_group | ? |   |   |
| Freq_group_name | ? |   |   |
| Flag_row | ? |   |   |

#### State Table

| LOFAR term | Relevant | IVOA term(s) | IVOA url(s) |
|---|---|---|---|
| Columns | ? |   |   |
