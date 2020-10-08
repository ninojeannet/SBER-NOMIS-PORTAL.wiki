# Full database parameters list

# 1. Input files format

## 1.1 File specification

- File extension: .csv
- Column separation: ,

## 1.2 Values specifications

- Glacier: glacier unique identifier
- Location: UP or DN
- Patch: A,B or C

|glacier    |location     |patch        | metric[unit]|
|-----------|-------------|-------------|-------------|
|GL1        |UP           |A            |45.6         |
|GL1        |UP           |B            |35.6         |
|GL1        |UP           |C            |25.6         |
|GL1        |DN           |A            |40.6         |

## 1.3 Metrics and units
This section contains a list of all the samples-specific and glacier-specific metrics with the corresponding unit and replicate number.

### 1.3.1 Field metrics

|Metric                                  |Metric ID    |Unit             |Replicates  |
|----------------------------------------|-------------|-----------------|------------|
|Country(common)                         |country      |str              |1           |
|Sampling date(common)                   |date         |YYYY/MM/DD       |1           |
|Sampling time(common)                   |time         |HH:MM            |1           |
|Longitude(common)                       |long         |decimal degrees  |1           |
|Latitude(common)                        |lat          |decimal degrees  |1           |
|Altitude(common)                        |alt          |m.a.s.l.         |1           |
|Water temperature                       |water_temp   |℃                |1           |
|pH                                      |ph           |pH               |1           |
|Conductivity                            |Eh           |μS cm-1          |1           |
|Turbidity                               |turb         |NTU              |1           |
|Dissolved oxygen                        |DO           |mg l-1           |1           |
|Air CO2                                 |air_CO2      |ppm              |1           |
|Water CO2                               |w_CO2        |mATM             |1           |
|Rock DNA present                        |rock_DNA     |boolean          |1           |


### 1.3.2 Microbial metrics


|Metric                                  |Metric ID    |Unit             |Replicates  |
|----------------------------------------|-------------|-----------------|------------|
|Chlorophyll-A                           |CHLA         |μg g-1           |3           |
|Extracelullar polymeric substances      |EPS          |μgC g-1          |1           |
|Enzyme 1: α-1,4-glucosidase             |e1_AG        |nmol g-1 h-1     |3           |
|Enzyme 2: β-1,4-glucosidase             |e2_BG        |nmol g-1 h-1     |3           |            
|Enzyme 3: leucine aminopeptidase        |e3_LAP       |nmol g-1 h-1     |3           |            
|Enzyme 4: β-1,4-n-acetylglucosaminidase |e4_NAG       |nmol g-1 h-1     |3           |            
|Enzyme 5: Acid (alkaline) phosphatase   |e5_AP        |nmol g-1 h-1     |3           |            
|Bacterial-production                    |BP           |[ngC g-1 h-1]    |2           |
|Water bacterial abundance               |wBA          |cells ml-1       |1           |
|Sediment bacterial abundance            |sBA          |cells g-1        |2           |
|Respiration                             |resp         |mg O2 g-1 h-1    |2           |


### 1.3.3 Biogeochemical metrics

|Metric                                  |Metric ID    |Unit             |Replicates  |
|----------------------------------------|-------------|-----------------|------------|
|Dissolved organic carbon                |DOC          |μg l-1           |3 up        |
|Dissolved organic matter                |DOM          |μg l-1           |3 up        |
|Absorbance at 254 nm	                 |Abs254       |m-1              |3 up        |
|Absorbance at 300 nm	                 |Abs300       |m-1              |3 up        |
|Specific UV Absorbance	                 |SUVA	       |mg C l-1 m-1     |3 up        |
|E2:E3 (Abs 250:365 nm)	                 |E2:E3	       |proportion       |3 up        |
|E4:E6 (Abs 465:665 nm)	                 |E4:E6	       |proportion       |3 up        |
|Slope  Absorbance range 275-295 nm	 |S275-295     |nm-1             |3 up        |
|Slope  Absorbance range 350-400 nm	 |S350-400     |nm-1             |3 up        |
|Slope  Absorbance range 300-700 nm	 |S300-700     |nm-1             |3 up        |
|Slope ratio (275-295:350-400nm)	 |SR	       |proportion       |3 up        |
|biological index	                 |BIX	       |proportion       |3 up        |
|fluorescence index	                 |FI	       |proportion       |3 up        |
|humification index	                 |HIX	       |proportion       |3 up        |
|Coble peak b	                         |coble_b      |RU               |3 up        |
|Coble peak t	                         |coble_t      |RU               |3 up        |
|Coble peak a                            |coble_a      |RU               |3 up        |
|Coble peak m	                         |coble_m      |RU               |3 up        |
|Coble peak c	                         |coble_c      |RU               |3 up        |
|Coble peak r	                         |coble_r      |RU               |3 up        |
|Total Suspended Solids Mineral Quartz   |TSS_1        |%                |1 up        |
|Total Suspended Solids Mineral Feldspar |TSS_2        |%                |1 up        |
|Total Suspended Solids Mineral Micas	 |TSS_3        |%                |1 up        |
|Total Suspended Solids Mineral Calcite  |TSS_4	       |%                |1 up        |
|Total Suspended Solids Mineral Clay     |TSS_5        |%                |1 up        |
|Total Suspended Solids Mineral Chlorite |TSS_5a       |%                |1 up        |
|Total Suspended Solids Mineral Illite   |TSS_5b       |%                |1 up        |
|Total Suspended Solids Mineral Kaolinite|TSS_5c       |%                |1 up        |
|Total Suspended Solids Mineral Smectite |TSS_5d       |%                |1 up        |
|Bedload geochemistry 10 Major elements  |To define    |%                |1           |
|Bedload geochemistry 40 Trace elements  |To define    |ppm              |1           |
|Ion 1:Sodium                            |i1_Na        |μg l-1           |1 up        |
|Ion 2:Potassium                         |i2_K         |μg l-1           |1 up        |
|Ion 3:Magnesium                         |i3_Mg        |μg l-1           |1 up        |
|Ion 4:Calcium                           |i4_Ca        |μg l-1           |1 up        |
|Ion 5:Chloride                          |i5_Cl        |μg l-1           |1 up        |
|Ion 6:Sulfate                           |i6_SO4       |μg l-1           |1 up        |
|Nutrients 1:Total Nitrogen              |n1_TN        |μg l-1           |1 up        |
|Nutrients 2:Total phosphorus            |n2_TP        |μg l-1           |1 up        |
|Nutrients 3:Soluble reactive phosphorus |n3_SRP       |μg l-1           |1 up        |
|Nutrients 4:Ammonium                    |n4_NH4       |μg l-1           |1 up        |
|Nutrients 5:Nitrate                     |n5_NO3       |μg l-1           |1 up        |
|Nutrients 6:Nitrite                     |n6_NO2       |μg l-1           |1 up        |
|Hydrogen stable isotope                 |d(D_H)       |per_mil          |1 up        |
|Oxygen stable isotope                   |d(18_16)     |per_mil          |1 up        |

### 1.3.5 Glaciological metrics

|metric                                |metric ID        |unit            |Replicates  |
|--------------------------------------|-----------------|----------------|------------|
|Randolph Glacier Inventory (version 6)|RGI v.6          |                |1           |
|Glacier type (GLIMS)                  |GLIMSID          |ID              |1           |
|Catchment area                        |A                |km2             |1           |
|Glacier surface area                  |SA               |km2             |1           |
|Glacier minimal elevation             |gl_min_el        |m               |1           |
|Glacier maximal elevation             |gl_max_el        |m               |1           |
|Mass balance information              |MB               |boolean         |1           |
|Upper sampling point distance to snout|snout_dist       |km              |1           |
|Upper to lower sampling point distance|up_dn_dist       |km              |1           |
|Ice volume loss between upper/lower   |ΔV               |km3             |1           |
|Debris coverage                       |DC               |boolean         |1           |
|Waterfall before sampling point       |waterfall        |boolean         |1           |
|Surrounding vegetation                |veg              |boolean         |1           |
