Currently the data is fairly long and the formatting is pretty raw. If you run this below, you'll get an output that looks like the following.

county.big.tbl <- psrccensus::get_acs_recs(geography='county',table.names=c('B03002'),years=c(2019), acs.type='acs1')
write.table(county.big.tbl, "clipboard", sep="\t", row.names=FALSE)

(result is truncated because the table is big)

| "GEOID" | "name"        | "state"      | "variable"   | "estimate" | "moe" | "label"                                                                              | "concept"                           | "census_geography" | "acs_type" | "year" |
|---------|---------------|--------------|--------------|------------|-------|--------------------------------------------------------------------------------------|-------------------------------------|--------------------|------------|--------|
| "53033" | "King County" | "Washington" | "B03002_001" | 2252782    | NA    | "Estimate!!Total:"                                                                   | "HISPANIC OR LATINO ORIGIN BY RACE" | "County"           | "acs1"     | 2019   |
| "53033" | "King County" | "Washington" | "B03002_002" | 2030140    | NA    | "Estimate!!Total:!!Not Hispanic or Latino:"                                          | "HISPANIC OR LATINO ORIGIN BY RACE" | "County"           | "acs1"     | 2019   |
| "53033" | "King County" | "Washington" | "B03002_003" | 1302544    | 3208  | "Estimate!!Total:!!Not Hispanic or Latino:!!White alone"                             | "HISPANIC OR LATINO ORIGIN BY RACE" | "County"           | "acs1"     | 2019   |
| "53033" | "King County" | "Washington" | "B03002_004" | 147822     | 4678  | "Estimate!!Total:!!Not Hispanic or Latino:!!Black or African American alone"         | "HISPANIC OR LATINO ORIGIN BY RACE" | "County"           | "acs1"     | 2019   |
| "53033" | "King County" | "Washington" | "B03002_005" | 13321      | 1990  | "Estimate!!Total:!!Not Hispanic or Latino:!!American Indian and Alaska Native alone" | "HISPANIC OR LATINO ORIGIN BY RACE" | "County"           | "acs1"     | 2019   |
| "53033" | "King County" | "Washington" | "B03002_006" | 424590     | 7085  | "Estimate!!Total:!!Not Hispanic or Latino:!!Asian alone"                             | "HISPANIC OR LATINO ORIGIN BY RACE" | "County"           | "acs1"     | 2019   |

What I think we should do is pivot the table so the first column is: Geography (name), the remaining column names are the labels (eventually we will parse them cleaner), 
