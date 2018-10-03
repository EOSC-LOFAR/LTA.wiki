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
| Time | No | Time <br> time <br> Time | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#time <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Time |
| Antenna1 | No |   |   |
| Antenna2 | No |   |   |
| Feed1 | No |   |   |
| Feed2 | No |   |   |
| Data_Desc_Id | No |   |   |
| Processor_Id | No |   |   |
| Field_Id | No |   |   |
| Uvw | No |   |   |
| Interval | Yes |   |   |
| Exposure | No | IntegrationTime <br> integrationTime <br> Obsexposure | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#IntegrationTime <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#integrationTime <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Obsexposure |
| Time_Centroid | No |   |   |
| Scan_Number | No |   |   |
| Array_Id | Yes |   |   |
| Observation_Id | Yes |   |   |
| State_Id | No |   |   |
| Data | No |   |   |
| Corrected_Data | No |   |   |
| Model_Data | No |   |   |
| Video_Point | No |   |   |
| Sigma | No |   |   |
| Weight | No |   |   |
| Weight_Spectrum | No |   |   |
| Flag | No |   |   |
| Flag_Category | No |   |   |
| Flag_Row | No |   |   |
| Lofar_Full_Res_Flag | No |   |   |

#### Antenna Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| Name | Yes |   |   |
| Lofar_station_id | No |   |   |
| Type | No |   |   |
| Mount | No |   |   |
| Position | No | Orientation <br> position | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Orientation <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#position |
| Offset | No |   |   |
| Dish_diameter | No |   |   |
| Lofar_phase_reference | No |   |   |
| Flag_row | No |   |   |


#### Data_description Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| SPECTRAL_WINDOW_ID | Yes |   |   |

#### Feed Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| POLARIZATION_TYPE | No |   |   |

#### Field Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| Name| Yes |   |   |
| Code| Yes |   |   |
| Time| No |   |   |
| Reference_dir | No |   |   |
| PHASE_DIR  | No |   |   |
| DELAY_DIR  | No |   |   |

#### Observation Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| TELESCOPE_NAME | Yes |   |   |
| TIME_RANGE | Yes |   |   |
| PROJECT | Yes |   |   |
| LOFAR_PROJECT_TITLE  | Yes |   |   |
| LOFAR_OBSERVATION_FREQUENCY_MAX | Yes |   |   |
| LOFAR_OBSERVATION_FREQUENCY_MIN | Yes |   |   |
| LOFAR_OBSERVATION_FREQUENCY_CENTER | Yes |   |   |
| LOFAR_ANTENNA_SET  | Yes |   |   |
| LOFAR_PIPELINE_NAME   | Yes |   |   |
| RELEASE_DATE    | Yes |   |   |

#### Pointing Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| DIRECTION | Yes |   |   |
| TARGET| Yes |   |   |

#### Polarization Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| NUM_CORR | Yes |   |   |
| CORR_ TYPE | Yes |   |   |

#### Processor Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| Columns | ? |   |   |

#### Source Table
Is optional in LOFAR 

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| Columns | ? |   |   |

#### Spectral_Window Table

| LOFAR term | Relevant | IVOA term(s) | IVOA URI(s) |
|---|---|---|---|
| Name | Yes |   |   |
| Ref_frequency | Yes |   |   |
| Chan_freq | No| Frequency <br> frequency <br> Emfreq | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IAUT93/IAUT93.rdf#Frequency <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/IVOAT/IVOAT.rdf#frequency <br> http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Emfreq |
| Chan_width | Yes |Instrbandwidth | http://www.ivoa.net/rdf/Vocabularies/vocabularies-20091007/UCD/UCD.rdf#Instrbandwidth |
| Meas_freq_ref | Yes |   |   |
| Effective_bw | No |   |   |
| Resolution | No |   |   |
| Total_bandwidth | Yes |   |   |
| Net_sideband | No |   |   |
| If_conv_chain | No |   |   |
| Freq_group | No |   |   |
| Freq_group_name | No |   |   |
| Flag_row | No |   |   |
| NUM_CHAN | Yes |  |  |

#### State Table

| LOFAR term | Relevant | IVOA term(s) | IVOA url(s) |
|---|---|---|---|
| Columns | No |   |   |
