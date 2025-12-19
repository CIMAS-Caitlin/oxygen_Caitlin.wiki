## Main Tab

| Abbreviation | Description | Detailed Description | Unit | Calculation |
| ---- | -------------- | ----- | --- | --- |
| Cruise | Cruise | identifying acronym for cruise associated with samples |  |  |
| Station | Station | station of sample |  |  |
| Cast | Cast | cast number of sample |  |  |
| Niskin | Niskin | niskin bottle number of sample |  |  |
| Depth | Depth | depth of sample; often not entered | m |  |
| Lat | Latitude | latitude |  |  |
| Lon | Longitude | longitude |  |  |
| Bottle # | Oxygen flask bottle number | oxygen flask number of sample (associated with flask volume) |  |  |
| Sample D | Date sample was taken | date sample was taken | mm/dd/yy |  |
| Run D | Date sample was run | date sample was run | mm/dd/yy |  |
| Blk, uL | Difference of the blank endpoint numbers | run during standardization of thiosulfate; value should be <2 uL; may take more than two runs to get difference <2 uL | uL |  |
| Vreg | Volume of the reagents | two reagents (manganous chloride and alkaline sodium hydroxide-sodium iodine solution) added during sampling; 1 mL each | mL |  |
| Draw T | Draw Temperature | temperature recorded when transfer of seawater from niskin bottle to oxygen flask; used to calculate density; during runs, can keep at a constant of 6.5 on WBTS and North cruises | C |  |
| Sal | Salinity | CTD sensors record the salinity of each sample when niskin bottle is fired; used to calculate density (need for converting oxygen values to micromole/kg); during runs, can keep at a constant of 34.91 on WBTS and North cruises | ppt |  |
| EP | Endpoint | calculated by program; amount of thiosulfate added to sample | mL |  |
| SW rho | Seawater density | calculated by program using draw temperature and salinity of seawater | g/cm^3 |  |
| Thio rho | Thiosulfate density | calculated by program using thiosulfate temperature | g/cm^3 |  |
| M. Thio. tL | Molarity of thiosulfate at thiosulfate temperature | calculated by program; molarity of thiosulfate at thiosulfate temperature; should be around 0.14 | mol/uL |  |
|M. Thio. 20C | Molarity of thiosulfate at standard temperature | calculated by program; molarity of Thiosulfate at standard temperature; 0.99821 is the density of freshwater at 20 degrees Celsius | mol/uL |  |
| Thio.tL | Thiosulfate temperature | temperature of thiosulfate continuously measured using thermometer on outside of thiosulfate bottle | C |  |
| VKIO3 | Volume of KIO3 dispensed | true volume dispensed when calibrating dispenser | mL |  |
| NKIO3 | Normality of KIO3 | normality of KIO3 standard; should be 0.01; often displayed on standard bottles | N |  |
| STD | Standard average | average of endpoints when standardizing thiosulfate; repeat process 3-4 times; calculate average ("good" averages are between 701 and 707) and standard deviation (<1 or <0.5) | mL |  |
| Vbot | Volume of flask | oxygen flask volume; refers to volume file uploaded to program | mL |  |
| Vbot.ts |Volume of flask at draw temperature | calculated by program; oxygen flask volume at draw temperature; 0.000001 is the thermal expansion of Pyrex glass | mL |  |
| O2.uM.l | Oxygen | calculated by program; Oxygen; 1000000000 is conversion from M to uM; 0.00000025 stiochiometry (4 to 1 ratio); 0.000000076 is taking into account the oxygen reagents | uM/L |  |
| O2.uM.kg | Oxygen | calculated by program; Oxygen | uM/kg |  |