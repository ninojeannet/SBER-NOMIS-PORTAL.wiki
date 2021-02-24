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
|Dissolved organic carbon                |doc          |μg l-1           |3 up        |
|Absorbance at 254 nm	                 |abs254       |m-1              |3 up        |
|Absorbance at 300 nm	                 |abs300       |m-1              |3 up        |
|Specific UV Absorbance	                 |suva	       |mg C l-1 m-1     |3 up        |
|E2:E3 (Abs 250:365 nm)	                 |e2e3	       |proportion       |3 up        |
|E4:E6 (Abs 465:665 nm)	                 |e4e6         |proportion       |3 up        |
|Slope  Absorbance range 275-295 nm	 |s275295     |nm-1             |3 up        |
|Slope  Absorbance range 350-400 nm	 |s350400     |nm-1             |3 up        |
|Slope  Absorbance range 300-700 nm	 |s300700     |nm-1             |3 up        |
|Slope ratio (275-295:350-400nm)	 |sr	       |proportion       |3 up        |
|biological index	                 |bix	       |proportion       |3 up        |
|fluorescence index	                 |fi	       |proportion       |3 up        |
|humification index	                 |hix	       |proportion       |3 up        |
|Coble peak t	                         |coble_t      |RU               |3 up        |
|Coble peak a                            |coble_a      |RU               |3 up        |
|Coble peak m	                         |coble_m      |RU               |3 up        |
|Coble peak c	                         |coble_c      |RU               |3 up        |
|Total Suspended Solids Mineral Quartz   |tss_1        |%                |1 up        |
|Total Suspended Solids Mineral Feldspar |tss_2        |%                |1 up        |
|Total Suspended Solids Mineral Micas	 |tss_3        |%                |1 up        |
|Total Suspended Solids Mineral Calcite  |tss_4	       |%                |1 up        |
|Total Suspended Solids Mineral Clay     |tss_5        |%                |1 up        |
|Total Suspended Solids Mineral Chlorite |tss_5a       |%                |1 up        |
|Total Suspended Solids Mineral Illite   |tss_5b       |%                |1 up        |
|Total Suspended Solids Mineral Kaolinite|tss_5c       |%                |1 up        |
|Total Suspended Solids Mineral Smectite |tss_5d       |%                |1 up        |
|Ion 1:Sodium                            |i1_na        |μg l-1           |1        |
|Ion 2:Potassium                         |i2_k        |μg l-1           |1        |
|Ion 3:Magnesium                         |i3_mg        |μg l-1           |1        |
|Ion 4:Calcium                           |i4_ca        |μg l-1           |1        |
|Ion 5:Chloride                          |i5_cl        |μg l-1           |1       |
|Ion 6:Sulfate                           |i6_so4       |μg l-1           |1        |
|Nutrients 1:Total Nitrogen              |n1_tn        |μg l-1           |1       |
|Nutrients 2:Total phosphorus            |n2_tp        |μg l-1           |1        |
|Nutrients 3:Soluble reactive phosphorus |n3_srp       |μg l-1           |1       |
|Nutrients 4:Ammonium                    |n4_nh4       |μg l-1           |1        |
|Nutrients 5:Nitrate                     |n5_no3       |μg l-1           |1       |
|Nutrients 6:Nitrite                     |n6_no2       |μg l-1           |1        |
|Hydrogen stable isotope                 |hydro_isotope       |per_mil          |1         |
|Oxygen stable isotope                   |oxy_isotope     |per_mil          |1        |

### 1.3.5 Glaciological metrics

|metric                                |metric ID        |unit            |Replicates  |
|--------------------------------------|-----------------|----------------|------------|
|Randolph Glacier Inventory (version 6)|rgi_v6         |                |1           |
|Glacier type (GLIMS)                  |glims_id          |ID              |1           |
| WGMS ID                 |wgms_id          |ID              |1           |
| Glacier Name                 |gl_name         |string              |1           |
| Mass balance data availability               |m_balance         |string              |1           |
| Mass balance observations               |mb_obs        |string              |1           |
|  Frontal variation data avail.              |fv_variation         |string              |1           |
| Frontal variation observations               |fv_obs         |string              |1           |
| Special event                |sp_event        |string              |1           |
| Glacier outline data source               |data_s       |string             |1           |
| Glacier outline time stamp               |data_ts       |string              |1           |
| Snout position data source               |sn_data        |string              |1           |
| Snout position time stamp               |sn_data_ts        |string             |1           |
| DEM data source               |dem_data        |string              |1           |
| DEM data time stamp               |dem_data_ts         |string             |1           |
| Mass balance data source               |mb_data_s        |string              |1           |
| Frontal variation data source               |fv_data_s         |string              |1           |
| Special event data source               |sp_event_s         |string             |1           |
| Snout latitude               | lat_sn        | DD             |1          |
| Snout longitude               | lon_sn        | DD             |1           |
| Snout elevation               | ele_sn        | m             |1           |
| Sampling point latitude                | lat_sp        | DD             |1 up / dn          |
| Sampling point longitude                | lon_sp        | DD             |1 up / dn          |
| Sampling point elevation               | ele_sp        | m             |1 up / dn          |
| Max elevation               | max_el        | m            |1 up / dn          |
| Mean elevation               | mean_el        | m             |1 up / dn          |
| Snout to sampling point distance               | sn_sp_dist         | m             |1 up / dn          |
|Snout to sampling point elevation diff.               | sn_sp_ele        | m            |1 up / dn          |
| Aspect of ablation zone               | abl_asp        | °             |1 up / dn          |
| Glacier surface area               | gl_sa        | km2             |1          |
| Glacier coverage                | gl_cov        | %             |1 up / dn          |
| Catchment area                | gl_a        | km2             |1 up / dn          |