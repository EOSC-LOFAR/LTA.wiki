## References

 - IVOA: [About](http://ivoa.net/about/index.html) | [Glossary](http://ivoa.net/astronomers/vo_glossary.html) | [Wiki](http://wiki.ivoa.net/twiki/bin/view/IVOA)
 - [MeasurementSet Description](https://www.astron.nl/lofarwiki/doku.php?id=public:documents:lofar_documents) ([pdf](https://www.astron.nl/lofarwiki/lib/exe/fetch.php?media=public:documents:ms2_description_for_lofar_2.08.01.pdf))
 - [IVOA Ontology of Astronomical Object Types](http://www.ivoa.net/documents/Notes/AstrObjectOntology/) in [OWL](http://wiki.ivoa.net/internal/IVOA/IvoaSemantics/ObjectTypes_1.500.owl)
 - [IVOA Ontology of Instruments](https://www.astro.umd.edu/~eshaya/astro-onto/)

## Ontology Mapping

### MeasurementSet

#### Main Table

| LOFAR term | IVOA term(s) | IVOA url(s) |
|---|---|---|
| Ms_Version |   |   |
| Lofar_Version |   |   |
| Time | time <br> epoch | http://www.astro.umd.edu/~eshaya/astro-onto/owl/IVOAO.owl#time <br> http://www.astro.umd.edu/~eshaya/astro-onto/owl/IVOAO.owl#standardEpoch |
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

#### Antenna Table

| LOFAR term | IVOA term(s) | IVOA url(s) |
|---|---|---|
| Name |   |   |
| Lofar_station_id |   |   |
| Type |   |   |
| Mount |   |   |
| Position | position | http://www.astro.umd.edu/~eshaya/astro-onto/owl/IVOAO.owl#position |
| Offset |   |   |
| Dish_diameter |   |   |
| Lofar_phase_reference |   |   |
| Flag_row |   |   |
| Num_chan |   |   |

#### Spectral_Window Table

| LOFAR term | IVOA term(s) | IVOA url(s) |
|---|---|---|
| Name |   |   |
| Ref_frequency |   |   |
| Chan_freq | frequency | http://www.astro.umd.edu/~eshaya/astro-onto/owl/physics.owl#frequency |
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
