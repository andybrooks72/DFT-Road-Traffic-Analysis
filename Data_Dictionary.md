# Data Dictionary

This dictionary describes the fields in the three fact datasets used by the road safety report.

**Source data:** DfT Road Casualty Statistics open dataset 2021-2025

**Field guide:** `dft-road-casualty-statistics-road-safety-open-dataset-data-guide-2025.xlsx`

## FactCollisions

**Source file:** [FactCollisions.csv](data/FactCollisions.csv)

**Rows:** 513,801

**Columns:** 44

| Field | Data type | Description | Code / format | Distinct values | Nulls | Example values |
|---|---|---|---:|---:|---:|---|
| `collision_index` | Text | unique value for each collision. The collision_index combines the collision_year and collision_ref_no to form a unique ID. It can be used to join to Vehicle and Casualty | — | 513,801 | 0 | `202417H105824`, `202517M115025`, `202517L306225`, `202417S104724` |
| `collision_year` | Integer | Collision Year | — | 5 | 0 | `2024`, `2025`, `2021`, `2023` |
| `collision_ref_no` | Text | In year id used by the police to reference a collision. It is not unique outside of the year, use collision_index for linking to other years | — | 510,837 | 0 | `17H105824`, `17M115025`, `17L306225`, `17S104724` |
| `location_easting_osgr` | Decimal | Null if not known | — | 245,276 | 53 | `448628.0`, `452379.0`, `459273.0`, `440460.0` |
| `location_northing_osgr` | Decimal | Null if not known | — | 263,601 | 53 | `533968.0`, `519038.0`, `523811.0`, `517548.0` |
| `longitude` | Decimal | Null if not known | — | 437,862 | 53 | `-1.247`, `-1.19147`, `-1.0839`, `-1.37599` |
| `latitude` | Decimal | Null if not known | — | 412,450 | 53 | `54.6984`, `54.56387`, `54.606`, `54.55157` |
| `police_force` | Integer | category introduced in 2019 | 1: Metropolitan Police<br>3: Cumbria<br>4: Lancashire<br>5: Merseyside<br>6: Greater Manchester<br>7: Cheshire<br>10: Northumbria<br>11: Durham<br>12: North Yorkshire<br>13: West Yorkshire<br>14: South Yorkshire<br>16: Humberside<br>17: Cleveland<br>20: West Midlands<br>21: Staffordshire<br>22: West Mercia<br>23: Warwickshire<br>30: Derbyshire<br>31: Nottinghamshire<br>32: Lincolnshire<br>… | 44 | 0 | `17`, `11`, `7`, `4` |
| `collision_severity` | Integer | Collision Severity | 1: Fatal<br>2: Serious<br>3: Slight | 3 | 0 | `2`, `3`, `1` |
| `number_of_vehicles` | Integer | Number Of Vehicles | — | 19 | 0 | `2`, `3`, `4`, `1` |
| `number_of_casualties` | Integer | Number Of Casualties | — | 26 | 0 | `1`, `3`, `2`, `6` |
| `date` | Text | Date | (DD/MM/YYYY) | 1,826 | 0 | `03/10/2024`, `29/11/2025`, `01/06/2025`, `20/04/2024` |
| `day_of_week` | Integer | Day Of Week | 1: Sunday<br>2: Monday<br>3: Tuesday<br>4: Wednesday<br>5: Thursday<br>6: Friday<br>7: Saturday | 7 | 0 | `5`, `7`, `1`, `6` |
| `time` | Text | Null if not known | (HH:MM) | 1,440 | 0 | `16:06`, `16:34`, `22:07`, `14:40` |
| `local_authority_district` | Integer | Local Authority District | 1: Westminster<br>2: Camden<br>3: Islington<br>4: Hackney<br>5: Tower Hamlets<br>6: Greenwich<br>7: Lewisham<br>8: Southwark<br>9: Lambeth<br>10: Wandsworth<br>11: Hammersmith and Fulham<br>12: Kensington and Chelsea<br>13: Waltham Forest<br>14: Redbridge<br>15: Havering<br>16: Barking and Dagenham<br>17: Newham<br>18: Bexley<br>19: Bromley<br>20: Croydon<br>… | 15 | 0 | `-1`, `241`, `470`, `240` |
| `local_authority_ons_district` | Text | Local Authority Ons District | E06000001: Hartlepool<br>E06000002: Middlesbrough<br>E06000003: Redcar and Cleveland<br>E06000004: Stockton-on-Tees<br>E06000005: Darlington<br>E06000006: Halton<br>E06000007: Warrington<br>E06000008: Blackburn with Darwen<br>E06000009: Blackpool<br>E06000010: Kingston upon Hull, City of<br>E06000011: East Riding of Yorkshire<br>E06000012: North East Lincolnshire<br>E06000013: North Lincolnshire<br>E06000014: York<br>E06000015: Derby<br>E06000016: Leicester<br>E06000017: Rutland<br>E06000018: Nottingham<br>E06000019: Herefordshire, County of <br>E06000020: Telford and Wrekin<br>… | 370 | 0 | `E06000001`, `E06000002`, `E06000003`, `E06000004` |
| `local_authority_highway` | Text | Local Authority Highway | E06000001: Hartlepool<br>E06000002: Middlesbrough<br>E06000003: Redcar and Cleveland<br>E06000004: Stockton-on-Tees<br>E06000005: Darlington<br>E06000006: Halton<br>E06000007: Warrington<br>E06000008: Blackburn with Darwen<br>E06000009: Blackpool<br>E06000010: Kingston upon Hull, City of<br>E06000011: East Riding of Yorkshire<br>E06000012: North East Lincolnshire<br>E06000013: North Lincolnshire<br>E06000014: York<br>E06000015: Derby<br>E06000016: Leicester<br>E06000017: Rutland<br>E06000018: Nottingham<br>E06000019: Herefordshire, County of <br>E06000020: Telford and Wrekin<br>… | 211 | 0 | `E06000001`, `E06000002`, `E06000003`, `E06000004` |
| `local_authority_highway_current` | Text | Field introdcued with 2024 data and maps all collisions to the lastest ONS boundaries (back to 2004) based on the recorded collision location | See latest ONS code list: https://geoportal.statistics.gov.uk/search?q=NAC_CTYUA&sort=Date%20Created%7Ccreated%7Cdesc | 208 | 0 | `E06000001`, `E06000002`, `E06000003`, `E06000004` |
| `first_road_class` | Integer | First Road Class | 1: Motorway<br>2: A(M)<br>3: A<br>4: B<br>5: C<br>6: Unclassified<br>-1: Data missing or out of range | 7 | 0 | `6`, `3`, `1`, `4` |
| `first_road_number` | Integer | First Road Number | 1 to 9999: Number range<br>-1: Unknown<br>0: first_road_class is C or Unclassified. These roads do not have official numbers so recorded as zero  | 3,616 | 0 | `0`, `171`, `1042`, `66` |
| `road_type` | Integer | Road Type | 1: Roundabout<br>2: One way street<br>3: Dual carriageway<br>6: Single carriageway<br>7: Slip road<br>9: Unknown<br>12: One way street/Slip road<br>-1: Data missing or out of range | 6 | 0 | `6`, `3`, `1`, `7` |
| `speed_limit` | Integer | 20,30,40,50,60,70 are the only valid speed limits on public highways | -1: Data missing or out of range<br>99: unknown (self reported) | 7 | 0 | `30`, `60`, `40`, `70` |
| `junction_detail_historic` | Integer | data collected in the 2011 STATS19 specification (or earlier) | 0: Not at junction or within 20 metres<br>1: Roundabout<br>2: Mini-roundabout<br>3: T or staggered junction<br>5: Slip road<br>6: Crossroads<br>7: More than 4 arms (not roundabout)<br>8: Private drive or entrance<br>9: Other junction<br>99: unknown (self reported)<br>-1: Data missing or out of range | 11 | 0 | `-1`, `0`, `1`, `2` |
| `junction_detail` | Integer | New field added with the 2024 data - data collected in or converted to the 2024 STATS19 specification | 0: Not at junction or within 20 metres<br>13: T or staggered junction<br>16: Crossroads<br>17: Junction with more than four arms (not roundabout)<br>18: Using private drive or entrance<br>19: Other junction<br>99: unknown (self reported)<br>-1: Data missing or out of range | 8 | 0 | `0`, `13`, `-1`, `19` |
| `junction_control` | Integer | Junction Control | 0: Not at junction or within 20 metres<br>1: Authorised person<br>2: Auto traffic signal<br>3: Stop sign<br>4: Give way or uncontrolled<br>-1: Data missing or out of range<br>9: unknown (self reported) | 6 | 0 | `-1`, `4`, `2`, `3` |
| `second_road_class` | Integer | Second Road Class | 0: Not at junction or within 20 metres<br>1: Motorway<br>2: A(M)<br>3: A<br>4: B<br>5: C<br>6: Unclassified<br>9: Unknown (self rep only)<br>-1: Data missing or out of range | 9 | 0 | `-1`, `6`, `3`, `4` |
| `second_road_number` | Integer | Second Road Number | 1 to 9999: Number range<br>-1: Unknown<br>0: first_road_class is C or Unclassified. These roads do not have official numbers so recorded as zero  | 3,356 | 0 | `-1`, `0`, `1027`, `6280` |
| `pedestrian_crossing_human_control_historic` | Integer | data collected in the 2011 STATS19 specification (or earlier) | 0: None within 50 metres <br>1: Control by school crossing patrol<br>2: Control by other authorised person<br>-1: Data missing or out of range<br>9: unknown (self reported) | 5 | 0 | `-1`, `0`, `9`, `2` |
| `pedestrian_crossing_physical_facilities_historic` | Integer | data collected in the 2011 STATS19 specification (or earlier) | 0: No physical crossing facilities within 50 metres<br>1: Zebra<br>4: Pelican, puffin, toucan or similar non-junction pedestrian light crossing<br>5: Pedestrian phase at traffic signal junction<br>7: Footbridge or subway<br>8: Central refuge<br>-1: Data missing or out of range<br>9: unknown (self reported) | 8 | 0 | `-1`, `5`, `0`, `1` |
| `pedestrian_crossing` | Integer | New field added with the 2024 data - data collected in or converted to the 2024 STATS19 specification | 0: No physical crossing facility within 50m<br>11: Human crossing control by school crossing patrol<br>12: Human crossing control by other authorised person<br>13: Zebra crossing<br>14: Pedestrian light crossing (pelican or puffin or toucan or similar)<br>15: Pedestrian phase at traffic signal<br>16: Footbridge or subway<br>17: Central refuge - no other controls<br>99: unknown (self reported)<br>-1: Data missing or out of range | 10 | 0 | `0`, `14`, `-1`, `17` |
| `light_conditions` | Integer | Light Conditions | 1: Daylight<br>4: Darkness - lights lit<br>5: Darkness - lights unlit<br>6: Darkness - no lighting<br>7: Darkness - lighting unknown<br>-1: Data missing or out of range | 6 | 0 | `1`, `4`, `6`, `7` |
| `weather_conditions` | Integer | Weather Conditions | 1: Fine no high winds<br>2: Raining no high winds<br>3: Snowing no high winds<br>4: Fine + high winds<br>5: Raining + high winds<br>6: Snowing + high winds<br>7: Fog or mist<br>8: Other<br>9: Unknown<br>-1: Data missing or out of range | 10 | 0 | `1`, `6`, `9`, `2` |
| `road_surface_conditions` | Integer | Road Surface Conditions | 1: Dry<br>2: Wet or damp<br>3: Snow<br>4: Frost or ice<br>5: Flood over 3cm. deep<br>6: Oil or diesel<br>7: Mud<br>-1: Data missing or out of range<br>9: unknown (self reported) | 7 | 0 | `1`, `2`, `4`, `3` |
| `special_conditions_at_site` | Integer | Special Conditions At Site | 0: None<br>1: Auto traffic signal - out<br>2: Auto signal part defective<br>3: Road sign or marking defective or obscured<br>4: Roadworks<br>5: Road surface defective<br>6: Oil or diesel<br>7: Mud<br>-1: Data missing or out of range<br>9: unknown (self reported) | 10 | 0 | `-1`, `0`, `1`, `9` |
| `carriageway_hazards_historic` | Integer | data collected in the 2011 STATS19 specification (or earlier) | 0: None<br>1: Vehicle load on road<br>2: Other object on road<br>3: Previous accident<br>4: Dog on road<br>5: Other animal on road<br>6: Pedestrian in carriageway - not injured<br>7: Any animal in carriageway (except ridden horse)<br>-1: Data missing or out of range<br>9: unknown (self reported) | 8 | 0 | `-1`, `9`, `0`, `2` |
| `carriageway_hazards` | Integer | New field added with the 2024 data - data collected in or converted to the 2024 STATS19 specification | 0: None<br>11: Defective traffic signals<br>12: Permanent road signing or markings defective or obscured or inadequate<br>13: Roadworks<br>14: Oil or diesel<br>15: Mud<br>16: Dislodged vehicle load in carriageway<br>17: Other object in carriageway<br>18: Involvement with previous collision<br>19: Pedestrian in carriageway - not injured<br>20: Any animal in carriageway (except ridden horse)<br>21: Poor or defective road surface<br>-1: Data missing or out of range<br>99: unknown (self reported) | 14 | 0 | `0`, `17`, `11`, `-1` |
| `urban_or_rural_area` | Integer | field introduced in 1994 | 1: Urban<br>2: Rural<br>3: Unallocated<br>-1: Data missing or out of range | 4 | 0 | `1`, `2`, `3`, `-1` |
| `did_police_officer_attend_scene_of_accident` | Integer | Did Police Officer Attend Scene Of Accident | 1: Yes<br>2: No<br>3: No - accident was reported using a self completion  form (self rep only)<br>-1: Data missing or out of range | 3 | 0 | `1`, `3`, `2` |
| `trunk_road_flag` | Integer | Trunk Road Flag | 1: Trunk (Roads managed by Highways England)<br>2: Non-trunk<br>-1: Data missing or out of range | 3 | 0 | `2`, `1`, `-1` |
| `lsoa_of_accident_location` | Text | England and Wales only. See Office for National Statistics (ONS) guidance: https://www.ons.gov.uk/methodology/geography/ukgeographies/censusgeography | — | 35,630 | 0 | `E01012005`, `E01012090`, `E01032560`, `E01012269` |
| `enhanced_severity_collision` | Integer | Enhanced Severity Collision | — | 6 | 0 | `7`, `6`, `3`, `5` |
| `collision_injury_based` | Integer | Collision Injury Based | 0: Based on severity reporting<br>1: Based on Injury code reporting | 2 | 0 | `1`, `0` |
| `collision_adjusted_severity_serious` | Decimal | Collision Adjusted Severity Serious | — | 25,538 | 0 | `1.0`, `0.0`, `0.07797`, `0.01769` |
| `collision_adjusted_severity_slight` | Decimal | Collision Adjusted Severity Slight | — | 25,539 | 0 | `0.0`, `1.0`, `0.92203`, `0.98231` |


## FactVehicles

**Source file:** [FactVehicles.csv](data/FactVehicles.csv)

**Rows:** 937,265

**Columns:** 32

| Field | Data type | Description | Code / format | Distinct values | Nulls | Example values |
|---|---|---|---:|---:|---:|---|
| `collision_index` | Text | unique value for each collision. The collision_index combines the collision_year and collision_ref_no to form a unique ID. It can be used to join to Vehicle and Casualty | — | 513,801 | 0 | `2021010308262`, `2021010346647`, `2021061092855`, `202154B757021` |
| `collision_year` | Integer | Collision Year | — | 5 | 0 | `2021`, `2022`, `2023`, `2024` |
| `collision_ref_no` | Text | In year id used by the police to reference a collision. It is not unique outside of the year, use collision_index for linking to other years | — | 510,837 | 0 | `010308262`, `010346647`, `061092855`, `54B757021` |
| `vehicle_reference` | Integer | unique value for each vehicle in a singular accident. Can be used to join a Casualty to a vehicle | — | 45 | 0 | `2`, `1`, `3`, `6` |
| `vehicle_type` | Integer | cateogory discontinued in 1999 specification | 1: Pedal cycle<br>2: Motorcycle 50cc and under<br>3: Motorcycle 125cc and under<br>4: Motorcycle over 125cc and up to 500cc<br>5: Motorcycle over 500cc<br>8: Taxi/Private hire car<br>9: Car<br>10: Minibus (8 - 16 passenger seats)<br>11: Bus or coach (17 or more pass seats)<br>16: Ridden horse<br>17: Agricultural vehicle<br>18: Tram<br>19: Van / Goods 3.5 tonnes mgw or under<br>20: Goods over 3.5t. and under 7.5t<br>21: Goods 7.5 tonnes mgw and over<br>22: Mobility scooter<br>23: Electric motorcycle<br>33: Personal powered transporter<br>90: Other vehicle<br>97: Motorcycle - unknown cc<br>… | 23 | 0 | `9`, `8`, `10`, `19` |
| `towing_and_articulation` | Integer | Towing And Articulation | 0: No tow/articulation<br>1: Articulated vehicle<br>2: Double or multiple trailer<br>3: Caravan<br>4: Single trailer<br>5: Other tow<br>9: unknown (self reported)<br>-1: Data missing or out of range | 8 | 0 | `0`, `9`, `3`, `-1` |
| `vehicle_manoeuvre_historic` | Integer | data collected in the 2011 STATS19 specification (or earlier) | 1: Reversing<br>2: Parked<br>3: Waiting to go - held up<br>4: Slowing or stopping<br>5: Moving off<br>6: U-turn<br>7: Turning left<br>8: Waiting to turn left<br>9: Turning right<br>10: Waiting to turn right<br>11: Changing lane to left<br>12: Changing lane to right<br>13: Overtaking moving vehicle - offside<br>14: Overtaking static vehicle - offside<br>15: Overtaking - nearside<br>16: Going ahead left-hand bend<br>17: Going ahead right-hand bend<br>18: Going ahead other<br>99: unknown (self reported)<br>-1: Data missing or out of range | 20 | 0 | `99`, `18`, `16`, `5` |
| `vehicle_manoeuvre` | Integer | New field added with the 2024 data - data collected in or converted to the 2024 STATS19 specification | 1: Reversing<br>2: Parked<br>3: Waiting to go ahead<br>4: Slowing or stopping<br>5: Moving off<br>6: U-turn<br>7: Turning left<br>8: Waiting to turn left<br>9: Turning right<br>10: Waiting to turn right<br>11: Changing lane to left<br>12: Changing lane to right<br>13: Over taking moving vehicle on its offside<br>14: Overtaking stationary vehicle on its offside<br>15: Overtaking on nearside (passengers side nearest kerb)<br>19: Going ahead<br>20: Parking<br>99: unknown (self reported)<br>-1: Data missing or out of range | 19 | 0 | `99`, `19`, `5`, `9` |
| `vehicle_direction_from` | Integer | both vehicle_direction_from and vehicle_direction_to should be 9 | 0: Parked<br>1: North<br>2: North East<br>3: East<br>4: South East<br>5: South<br>6: South West<br>7: West<br>8: North West<br>9: unknown (self reported)<br>-1: Data missing or out of range | 11 | 0 | `9`, `3`, `6`, `1` |
| `vehicle_direction_to` | Integer | both vehicle_direction_from and vehicle_direction_to should be 9 | 0: Parked<br>1: North<br>2: North East<br>3: East<br>4: South East<br>5: South<br>6: South West<br>7: West<br>8: North West<br>9: unknown (self reported)<br>-1: Data missing or out of range | 11 | 0 | `9`, `7`, `2`, `5` |
| `vehicle_location_restricted_lane_historic` | Integer | data collected in the 2011 STATS19 specification (or earlier) | 0: On main c'way - not in restricted lane<br>1: Tram/Light rail track<br>2: Bus lane<br>3: Busway (including guided busway)<br>4: Cycle lane (on main carriageway)<br>5: Cycleway or shared use footway (not part of  main carriageway)<br>6: On lay-by or hard shoulder<br>7: Entering lay-by or hard shoulder<br>8: Leaving lay-by or hard shoulder<br>9: Footway (pavement)<br>10: Not on carriageway<br>99: unknown (self reported)<br>-1: Data missing or out of range | 12 | 0 | `99`, `0`, `2`, `9` |
| `vehicle_location_restricted_lane` | Integer | New field added with the 2024 data - data collected in or converted to the 2024 STATS19 specification | 0: On main carriageway (not in restricted lane)<br>1: Tram or Light rail track<br>2: Bus lane or Busway<br>4: Cycle lane (on main carriageway)<br>5: Cycleway or shared use footway (not part of main carriageway)<br>6: Lay-by or hard shoulder<br>9: Footway (pavement)<br>99: unknown (self reported)<br>-1: Data missing or out of range | 9 | 0 | `99`, `0`, `2`, `9` |
| `junction_location` | Integer | Junction Location | 0: Not at or within 20 metres of junction<br>1: Approaching junction or waiting/parked at junction approach<br>2: Cleared junction or waiting/parked at junction exit<br>3: Leaving roundabout<br>4: Entering roundabout<br>5: Leaving main road<br>6: Entering main road<br>7: Entering from slip road<br>8: Mid Junction - on roundabout or on main road<br>9: unknown (self reported)<br>-1: Data missing or out of range | 11 | 0 | `9`, `0`, `1`, `6` |
| `skidding_and_overturning` | Integer | Skidding And Overturning | 0: None<br>1: Skidded<br>2: Skidded and overturned<br>3: Jackknifed<br>4: Jackknifed and overturned<br>5: Overturned<br>9: unknown (self reported)<br>-1: Data missing or out of range | 8 | 0 | `9`, `1`, `0`, `5` |
| `hit_object_in_carriageway` | Integer | Hit Object In Carriageway | 0: None<br>1: Previous accident<br>2: Road works<br>4: Parked vehicle<br>5: Bridge (roof)<br>6: Bridge (side)<br>7: Bollard or refuge<br>8: Open door of vehicle<br>9: Central island of roundabout<br>10: Kerb<br>11: Other object<br>12: Any animal (except ridden horse)<br>99: unknown (self reported)<br>-1: Data missing or out of range | 14 | 0 | `99`, `0`, `4`, `9` |
| `vehicle_leaving_carriageway` | Integer | Vehicle Leaving Carriageway | 0: Did not leave carriageway<br>1: Nearside<br>2: Nearside and rebounded<br>3: Straight ahead at junction<br>4: Offside on to central reservation<br>5: Offside on to centrl res + rebounded<br>6: Offside - crossed central reservation<br>7: Offside<br>8: Offside and rebounded<br>9: unknown (self reported)<br>-1: Data missing or out of range | 11 | 0 | `9`, `0`, `6`, `1` |
| `hit_object_off_carriageway` | Integer | Hit Object Off Carriageway | 0: None<br>1: Road sign or traffic signal<br>2: Lamp post<br>3: Telegraph or electricity pole<br>4: Tree<br>5: Bus stop or bus shelter<br>6: Central crash barrier<br>7: Near/Offside crash barrier<br>8: Submerged in water<br>9: Entered ditch<br>10: Other permanent object<br>11: Wall or fence<br>99: unknown (self reported)<br>-1: Data missing or out of range | 14 | 0 | `99`, `0`, `11`, `10` |
| `first_point_of_impact` | Integer | First Point Of Impact | 0: Did not impact<br>1: Front<br>2: Back<br>3: Offside<br>4: Nearside<br>9: unknown (self reported)<br>-1: Data missing or out of range | 7 | 0 | `9`, `1`, `4`, `3` |
| `vehicle_left_hand_drive` | Integer | Vehicle Left Hand Drive | 1: No<br>2: Yes<br>9: Unknown<br>-1: Data missing or out of range | 4 | 0 | `9`, `1`, `2`, `-1` |
| `journey_purpose_of_driver_historic` | Integer | data collected in the 2011 STATS19 specification (or earlier) | 1: Journey as part of work<br>2: Commuting to/from work<br>3: Taking pupil to/from school<br>4: Pupil riding to/from school<br>5: Other<br>6: Not known<br>15: Other/Not known<br>-1: Data missing or out of range | 7 | 0 | `6`, `2`, `5`, `1` |
| `journey_purpose_of_driver` | Integer | New field added with the 2024 data - data collected in or converted to the 2024 STATS19 specification | 1: Journey as part of work<br>2: Commuting to or from work<br>6: Not known or not requested<br>7: Education and educational escort<br>8: Emergency vehicle (blue light) on response<br>9: Personal business or leisure<br>-1: Data missing or out of range | 7 | 0 | `6`, `2`, `1`, `7` |
| `sex_of_driver` | Integer | Sex Of Driver | 1: Male<br>2: Female<br>3: Not known<br>-1: Data missing or out of range | 4 | 0 | `1`, `2`, `3`, `-1` |
| `age_of_driver` | Integer | Age Of Driver | -1: Data missing or out of range | 103 | 0 | `48`, `35`, `30`, `75` |
| `age_band_of_driver` | Integer | Age Band Of Driver | 1: 0 - 5<br>2: 6 - 10<br>3: 11 - 15<br>4: 16 - 20<br>5: 21 - 25<br>6: 26 - 35<br>7: 36 - 45<br>8: 46 - 55<br>9: 56 - 65<br>10: 66 - 75<br>11: Over 75<br>-1: Data missing or out of range | 12 | 0 | `8`, `6`, `10`, `4` |
| `engine_capacity_cc` | Integer | Engine Capacity Cc | -1: Data missing or out of range | 1,523 | 0 | `1395`, `1498`, `1984`, `1968` |
| `propulsion_code` | Integer | Propulsion Code | 1: Petrol<br>2: Heavy oil<br>3: Electric<br>4: Steam<br>5: Gas<br>6: Petrol/Gas (LPG)<br>7: Gas/Bi-fuel<br>8: Hybrid electric<br>9: Gas Diesel<br>10: New fuel technology<br>11: Fuel cells<br>12: Electric diesel<br>-1: Undefined | 13 | 0 | `1`, `2`, `8`, `-1` |
| `age_of_vehicle` | Integer | Age Of Vehicle | — | 99 | 0 | `3`, `4`, `0`, `9` |
| `generic_make_model` | Text | field introduced in 2020 | -1: Data missing or out of range | 958 | 0 | `AUDI Q3`, `-1`, `FORD MODEL MISSING`, `HONDA CRV` |
| `driver_imd_decile` | Integer | field introduced in 2016 | 1: Most deprived 10%<br>2: More deprived 10-20%<br>3: More deprived 20-30%<br>4: More deprived 30-40%<br>5: More deprived 40-50%<br>6: Less deprived 40-50%<br>7: Less deprived 30-40%<br>8: Less deprived 20-30%<br>9: Less deprived 10-20%<br>10: Least deprived 10%<br>-1: Data missing or out of range | 11 | 0 | `7`, `2`, `-1`, `6` |
| `lsoa_of_driver` | Text | England and Wales only. See Office for National Statistics (ONS) guidance: https://www.ons.gov.uk/methodology/geography/ukgeographies/censusgeography | — | 36,673 | 0 | `E01021173`, `E01033090`, `-1`, `E01022225` |
| `escooter_flag` | Integer | field introduced in 2023 | 1: Vehicle was an e-scooter<br>0: Vehicle was not an e-scooter<br>1: Casualty was using an e-scooter<br>0: Casualty was not using an e-scooter | 2 | 0 | `0`, `1` |
| `driver_distance_banding` | Integer | field introduced in 2023 | 1: Collision occurred within 5km of drivers home postcode<br>2: Collision occurred between 5.001 and 10km of drivers home postcode<br>3: Collision occurred between 10.001 and 20km of drivers home postcode<br>4: Collision occurred between 20.001 and 100km of drivers home postcode<br>5: Collision occurred over 100km of drivers home postcode<br>-1 | 6 | 0 | `-1`, `1`, `4`, `2` |


## FactCasualties

**Source file:** [FactCasualties.csv](data/FactCasualties.csv)

**Rows:** 652,821

**Columns:** 24

| Field | Data type | Description | Code / format | Distinct values | Nulls | Example values |
|---|---|---|---:|---:|---:|---|
| `collision_index` | Text | unique value for each collision. The collision_index combines the collision_year and collision_ref_no to form a unique ID. It can be used to join to Vehicle and Casualty | — | 513,801 | 0 | `2022522205219`, `2021010288881`, `2021010288939`, `2021010289554` |
| `collision_year` | Integer | Collision Year | — | 5 | 0 | `2022`, `2021`, `2023`, `2024` |
| `collision_ref_no` | Text | In year id used by the police to reference a collision. It is not unique outside of the year, use collision_index for linking to other years | — | 510,837 | 0 | `522205219`, `010288881`, `010288939`, `010289554` |
| `vehicle_reference` | Integer | unique value for each vehicle in a singular accident. Can be used to join a Casualty to a vehicle | — | 38 | 0 | `2`, `1`, `3`, `4` |
| `casualty_reference` | Integer | unique value for each casualty in a singular accident (historical years may be unique to a singular vehicle in a road accident) | — | 145 | 0 | `1`, `2`, `3`, `126` |
| `casualty_class` | Integer | Casualty Class | 1: Driver or rider<br>2: Passenger<br>3: Pedestrian | 3 | 0 | `1`, `3`, `2` |
| `sex_of_casualty` | Integer | Sex Of Casualty | 1: Male<br>2: Female<br>9: unknown (self reported)<br>-1: Data missing or out of range | 4 | 0 | `1`, `2`, `-1`, `9` |
| `age_of_casualty` | Integer | Age Of Casualty | -1: Data missing or out of range | 104 | 0 | `20`, `7`, `21`, `11` |
| `age_band_of_casualty` | Integer | Age Band Of Casualty | 1: 0 - 5<br>2: 6 - 10<br>3: 11 - 15<br>4: 16 - 20<br>5: 21 - 25<br>6: 26 - 35<br>7: 36 - 45<br>8: 46 - 55<br>9: 56 - 65<br>10: 66 - 75<br>11: Over 75<br>-1: Data missing or out of range | 12 | 0 | `4`, `2`, `5`, `3` |
| `casualty_severity` | Integer | Casualty Severity | 1: Fatal<br>2: Serious<br>3: Slight | 3 | 0 | `2`, `3`, `1` |
| `pedestrian_location` | Integer | Pedestrian Location | 0: Not a Pedestrian<br>1: Crossing on pedestrian crossing facility<br>2: Crossing in zig-zag approach lines<br>3: Crossing in zig-zag exit lines<br>4: Crossing elsewhere within 50m. of pedestrian crossing<br>5: In carriageway, crossing elsewhere<br>6: On footway or verge<br>7: On refuge, central island or central reservation<br>8: In centre of carriageway - not on refuge, island or central reservation<br>9: In carriageway, not crossing<br>10: Unknown or other<br>-1: Data missing or out of range | 12 | 0 | `0`, `9`, `8`, `5` |
| `pedestrian_movement` | Integer | Pedestrian Movement | 0: Not a Pedestrian<br>1: Crossing from driver's nearside<br>2: Crossing from nearside - masked by parked or stationary vehicle<br>3: Crossing from driver's offside<br>4: Crossing from offside - masked by  parked or stationary vehicle<br>5: In carriageway, stationary - not crossing  (standing or playing)<br>6: In carriageway, stationary - not crossing  (standing or playing) - masked by parked or stationary vehicle<br>7: Walking along in carriageway, facing traffic<br>8: Walking along in carriageway, back to traffic<br>9: Unknown or other<br>-1: Data missing or out of range | 11 | 0 | `0`, `6`, `4`, `1` |
| `car_passenger` | Integer | Car Passenger | 0: Not car passenger<br>1: Front seat passenger<br>2: Rear seat passenger<br>9: unknown (self reported)<br>-1: Data missing or out of range | 5 | 0 | `0`, `-1`, `2`, `1` |
| `bus_or_coach_passenger` | Integer | Bus Or Coach Passenger | 0: Not a bus or coach passenger<br>1: Boarding<br>2: Alighting<br>3: Standing passenger<br>4: Seated passenger<br>9: unknown (self reported)<br>-1: Data missing or out of range | 7 | 0 | `0`, `1`, `-1`, `3` |
| `pedestrian_road_maintenance_worker` | Integer | 2005 specification only | 0: No / Not applicable<br>1: Yes<br>2: Not Known<br>3: Probable<br>-1: Data missing or out of range | 4 | 0 | `0`, `2`, `-1`, `1` |
| `casualty_type` | Integer | dropped in 1999 specification | 0: Pedestrian<br>1: Cyclist<br>2: Motorcycle 50cc and under rider or passenger<br>3: Motorcycle 125cc and under rider or passenger<br>4: Motorcycle over 125cc and up to 500cc rider or  passenger<br>5: Motorcycle over 500cc rider or passenger<br>8: Taxi/Private hire car occupant<br>9: Car occupant<br>10: Minibus (8 - 16 passenger seats) occupant<br>11: Bus or coach occupant (17 or more pass seats)<br>16: Horse rider<br>17: Agricultural vehicle occupant<br>18: Tram occupant<br>19: Van / Goods vehicle (3.5 tonnes mgw or under) occupant<br>20: Goods vehicle (over 3.5t. and under 7.5t.) occupant<br>21: Goods vehicle (7.5 tonnes mgw and over) occupant<br>22: Mobility scooter rider<br>23: Electric motorcycle rider or passenger<br>23: Personal Powered Transporter<br>90: Other vehicle occupant<br>… | 24 | 0 | `-1`, `0`, `1`, `2` |
| `casualty_imd_decile` | Integer | field introduced in 2016 | 1: Most deprived 10%<br>2: More deprived 10-20%<br>3: More deprived 20-30%<br>4: More deprived 30-40%<br>5: More deprived 40-50%<br>6: Less deprived 40-50%<br>7: Less deprived 30-40%<br>8: Less deprived 20-30%<br>9: Less deprived 10-20%<br>10: Least deprived 10%<br>-1: Data missing or out of range | 11 | 0 | `4`, `1`, `3`, `2` |
| `lsoa_of_casualty` | Text | England and Wales only. See Office for National Statistics (ONS) guidance: https://www.ons.gov.uk/methodology/geography/ukgeographies/censusgeography | — | 36,519 | 0 | `E01033362`, `E01004340`, `E01001823`, `E01000931` |
| `enhanced_casualty_severity` | Integer | category introduced where collected in 2023 | 1: Fatal<br>5: Very Serious<br>6: Moderately Serious<br>7: Less Serious<br>3: Slight<br>-1: Data missing or out of range | 6 | 0 | `-1`, `3`, `5`, `7` |
| `casualty_injury_based` | Integer | Casualty Injury Based | 0: Based on severity reporting<br>1: Based on Injury code reporting | 2 | 0 | `0`, `1` |
| `casualty_adjusted_severity_serious` | Decimal | Casualty Adjusted Severity Serious | — | 24,545 | 0 | `1.0`, `0.0`, `0.13352`, `0.16205` |
| `casualty_adjusted_severity_slight` | Decimal | Casualty Adjusted Severity Slight | — | 24,545 | 0 | `0.0`, `1.0`, `0.86648`, `0.83795` |
| `casualty_distance_banding` | Integer | field introduced in 2023 | 1: Collision occurred within 5km of casualties home postcode<br>2: Collision occurred between 5.001 and 10km of casualties home postcode<br>3: Collision occurred between 10.001 and 20km of casualties home postcode<br>4: Collision occurred between 20.001 and 100km of casualties home postcode<br>5: Collision occurred over 100km of casualties home postcode<br>-1: Data missing or out of range | 6 | 0 | `-1`, `1`, `2`, `4` |
| `escooter_flag` | Integer | field introduced in 2023 | 1: Vehicle was an e-scooter<br>0: Vehicle was not an e-scooter<br>1: Casualty was using an e-scooter<br>0: Casualty was not using an e-scooter | 2 | 0 | `0`, `1` |


# Measures Dictionary

This section describes the measures in [`_Measures.tmdl`](_Measures.tmdl).

| Measure | Display folder | Description |
|---|---|---|
| `Total Collisions` | KPIs | Counts the distinct number of collision incidents recorded in the dataset. |
| `Total Vehicles` | KPIs | Counts the total number of vehicles involved in collisions. |
| `Total Casualties` | KPIs | Counts the total number of casualties recorded in collisions. |
| `Fatal Collisions` | KPIs | Counts collisions with fatal severity (severity = 1). |
| `Serious Collisions` | KPIs | Counts collisions with serious severity (severity = 2). |
| `Slight Collisions` | KPIs | Counts collisions with slight severity (severity = 3). |
| `Fatality Rate` | Rates | Divides Fatal Casualties by Total Collisions to produce a fatality rate percentage. |
| `Casualties per Collision` | Rates | Divides Total Casualties by Total Collisions to find average casualties per collision. |
| `Vehicles per Collision` | Rates | Divides Total Vehicles by Total Collisions to find average vehicles per collision. |
| `Collisions Previous Year` | Time Intelligence | Calculates total collisions from the same period in the prior year using SAMEPERIODLASTYEAR. |
| `Collision YoY %` | Rates | Year-over-year percentage change in total collisions compared to the previous year. |
| `Highest Collision Year` | Time Intelligence | Returns the calendar year with the highest number of recorded collisions. |
| `Highest Casualty Year` | Time Intelligence | Returns the calendar year with the highest number of recorded casualties. |
| `Fatal Casualties` | KPIs | Calculates the count of fatalities (casualty_severity = 1) from the FactCasualties table. |
| `Serious Casualties` | KPIs | Calculates the count of serious injuries (casualty_severity = 2) from the FactCasualties table. |
| `Slight Casualties` | KPIs | Calculates the count of slight injuries (casualty_severity = 3) from the FactCasualties table. |
| `Collisions by Vehicle Type` | Vehicle Analysis | Counts distinct collision indices from FactVehicles to analyze collisions by vehicle type. |
| `Total Police Forces` | Geography | Counts distinct police forces recorded in the FactCollisions table. |
| `Highest Collision Police Force` | Geography | Identifies the police force with the highest collision volume across all forces. |
| `Authority Coverage %` | Geography | Percentage of collisions that have a local authority district recorded. |
| `Police Force Coverage %` | Geography | Percentage of collisions that have a police force value recorded. |
| `Highest Police Force Casualties` | Geography | Identifies the police force with the highest casualty count. |
| `Urban Collisions` | Geography | Calculates collisions occurring in urban areas (urban_or_rural_area = 1). |
| `Urban Collision %` | Rates | Percentage of all collisions that occurred in urban areas. |
| `Rural Collision %` | Rates | Percentage of all collisions that occurred in rural areas. |
| `Urban Collision Insight` | Insights\Geography | Returns a text insight stating what percentage of collisions are urban. |
| `Fatal Collision Rate` | Rates | Calculates the rate of fatal collisions relative to total collisions. |
| `Most Common Weather` | Environmental | Identifies the weather condition associated with the highest number of collisions. |
| `Most Common Road Condition` | Environmental | Identifies the road surface condition associated with the highest number of collisions. |
| `Most Common Vehicle Category` | Vehicle Analysis | Identifies the vehicle category with the highest vehicle count. |
| `Average Driver Age` | Vehicle Analysis | Calculates the average age of drivers involved in collisions. |
| `Average Vehicle Age` | Vehicle Analysis | Calculates the average age of vehicles involved in collisions. |
| `Casualty Fatality Rate` | Rates | Divides Fatal Casualties by Total Casualties to produce a fatality rate percentage. |
| `Collision Trend Insight` | Insights\Overview | Returns a text insight stating which year had the peak collision volume. |
| `Slight Collision %` | Rates | Divides Slight Collisions by Total Collisions to produce a slight collision percentage. |
| `Severity Insight` | Insights\Overview | Returns a text insight about the distribution of collision severities. |
| `Vehicle Category Insight` | Insights\Overview | Returns a text insight about which vehicle category had the most collisions. |
| `Fatality Insight` | Insights\Overview | Returns a text insight about what percentage of casualties were fatalities. |
| `Police Force Insight` | Insights\Geography | Returns a text insight about which police force had the highest collision volume. |
| `Severity Colour` | Formatting | Returns a hex color code based on the selected severity level. |
| `Gender Colour` | Formatting | Returns a hex color code based on the selected gender. |
| `Highest Collision Force Insight` | Insights\Geography | Returns a text insight about which police force had the highest collision count. |
| `Highest Casualty Force Insight` | Insights\Geography | Returns a text insight about which police force had the highest casualty count. |
| `Urban Rural Insight` | Insights\Geography | Returns a text insight about the percentage of collisions occurring in urban areas. |
| `Highest Fatal Rate Force` | Geography | Identifies the police force with the highest fatal collision rate. |
| `Fatal Rate Insight` | Insights\Geography | Returns a text insight about which force had the highest fatal collision rate. |
| `Weather Insight` | Insights\Environment | Returns a text insight about which weather condition had the most collisions. |
| `Road Surface Insight` | Insights\Environment | Returns a text insight about the most commonly recorded road surface condition. |
| `Most Common Light Condition` | Environmental | Identifies the lighting condition associated with the highest number of collisions. |
| `Light Condition Insight` | Insights\Environment | Returns a text insight about the most frequently recorded lighting condition. |
| `Highest Fatal Speed Limit` | Environmental | Identifies the speed limit associated with the highest fatal collision rate. |
| `Speed Limit Insight` | Insights\Environment | Returns a text insight about the speed limit with the highest fatal collision rate. |
| `Environmental Key Findings` | Insights\Environment | Combines road surface severity and speed limit insights as key findings. |
| `Serious or Fatal Collisions` | Environmental | Calculates total collisions where severity is 1 (fatal) or 2 (serious). |
| `Serious or Fatal Rate` | Rates | Divides Serious or Fatal Collisions by Total Collisions to produce a rate percentage. |
| `Highest Risk Road Surface` | Environmental | Identifies the road surface condition with the highest serious/fatal collision rate. |
| `Highest Risk Road Surface Rate` | Environmental | Returns the numeric risk rate for the highest risk road surface. |
| `Road Surface Severity Insight` | Insights\Environment | Returns a text insight about which road surface has the highest serious/fatal collision proportion. |
| `Police Force Key Findings` | Insights\Geography | Combines highest collision force, highest casualty force, urban/rural, and fatal rate insights. |
| `Overview Key Findings` | Insights\Overview | Combines collision trend, severity, vehicle category, and fatality insights as overview findings. |
| `Most Common Driver Age Group` | Vehicle Analysis | Identifies the driver age group with the highest vehicle count. |
| `Most Common Journey Purpose` | Vehicle Analysis | Identifies the most commonly recorded journey purpose. |
| `Journey Purpose Insight` | Insights\Vehicle | Returns a text insight about the most commonly recorded journey purpose. |
| `Average Driver Age Insight` | Insights\Vehicle | Returns a text insight about the average age of drivers involved in collisions. |
| `Male Drivers` | Vehicle Analysis | Calculates the count of male drivers involved in collisions. |
| `Male Driver Percentage` | Rates | Calculates the percentage of drivers who were male. |
| `Gender Insight` | Insights\Vehicle | Returns a text insight about the percentage of male drivers in collisions. |
| `Vehicles Key Findings` | Insights\Vehicle | Combines vehicle category, driver age, age group, and gender insights as key findings. |
| `Driver Age Insight` | Insights\Vehicle | Returns a text insight about the most common driver age group in collisions. |
| `Most Common Casualty Category` | Casualty Analysis | Identifies the casualty category with the highest casualty count. |
| `Casualty Category Insight` | Insights\Casualty | Returns a text insight about which casualty category was most common. |
| `Most Affected Age Group` | Casualty Analysis | Identifies the age group with the highest number of casualties. |
| `Age Group Insight` | Insights\Casualty | Returns a text insight about the age group most affected by casualties. |
| `Male Casualties` | Casualty Analysis | Calculates the count of male casualties from the FactCasualties table. |
| `Male Casualty Percentage` | Rates | Calculates the percentage of casualties who were male. |
| `Male Gender Insight` | Insights\Casualty | Returns a text insight about the percentage of casualties who were male. |
| `Slight Casualty Percentage` | Rates | Divides Slight Casualties by Total Casualties to produce a percentage. |
| `Casualty Severity Insight` | Insights\Casualty | Returns a text insight about the proportion of slight casualties. |
| `Casualty Fatality Rate Insight` | Insights\Casualty | Returns a text insight about what percentage of casualties were fatal. |
| `Casualty Key Findings` | Insights\Casualty | Combines casualty category, age group, male gender, severity, and fatality rate insights. |

## Measure Expressions

### Total Collisions

**Display folder:** KPIs

Counts the distinct number of collision incidents recorded in the dataset.

```dax
DISTINCTCOUNT(FactCollisions[collision_index]
)
```

### Total Vehicles

**Display folder:** KPIs

Counts the total number of vehicles involved in collisions.

```dax
COUNTROWS(FactVehicles
)
```

### Total Casualties

**Display folder:** KPIs

Counts the total number of casualties recorded in collisions.

```dax
COUNTROWS(FactCasualties
)
```

### Fatal Collisions

**Display folder:** KPIs

Counts collisions with fatal severity (severity = 1).

```dax
CALCULATE(
[Total Collisions],
FactCollisions[collision_severity] = 1
)
```

### Serious Collisions

**Display folder:** KPIs

Counts collisions with serious severity (severity = 2).

```dax
CALCULATE(
[Total Collisions],
FactCollisions[collision_severity] = 2
)
```

### Slight Collisions

**Display folder:** KPIs

Counts collisions with slight severity (severity = 3).

```dax
CALCULATE(
[Total Collisions],
FactCollisions[collision_severity] = 3
)
```

### Fatality Rate

**Display folder:** Rates

Divides Fatal Casualties by Total Collisions to produce a fatality rate percentage.

```dax
DIVIDE(
[Fatal Casualties],
[Total Collisions]
)
```

### Casualties per Collision

**Display folder:** Rates

Divides Total Casualties by Total Collisions to find average casualties per collision.

```dax
DIVIDE(
[Total Casualties],
[Total Collisions]
)
```

### Vehicles per Collision

**Display folder:** Rates

Divides Total Vehicles by Total Collisions to find average vehicles per collision.

```dax
DIVIDE(
[Total Vehicles],
[Total Collisions]
)
```

### Collisions Previous Year

**Display folder:** Time Intelligence

Calculates total collisions from the same period in the prior year using SAMEPERIODLASTYEAR.

```dax
CALCULATE(
[Total Collisions],
SAMEPERIODLASTYEAR(DimDate[Date])
)
```

### Collision YoY %

**Display folder:** Rates

Year-over-year percentage change in total collisions compared to the previous year.

```dax
DIVIDE(
[Total Collisions] - [Collisions Previous Year],
[Collisions Previous Year]
)
```

### Highest Collision Year

**Display folder:** Time Intelligence

Returns the calendar year with the highest number of recorded collisions.

```dax
MAXX(
TOPN(
1,
VALUES(DimDate[Year]),
[Total Collisions],
DESC
),
DimDate[Year]
)
```

### Highest Casualty Year

**Display folder:** Time Intelligence

Returns the calendar year with the highest number of recorded casualties.

```dax
MAXX(
TOPN(
1,
VALUES(DimDate[Year]),
[Total Casualties],
DESC
),
DimDate[Year]
)
```

### Fatal Casualties

**Display folder:** KPIs

Calculates the count of fatalities (casualty_severity = 1) from the FactCasualties table.

```dax
CALCULATE(
[Total Casualties],
FactCasualties[casualty_severity] = 1
)
```

### Serious Casualties

**Display folder:** KPIs

Calculates the count of serious injuries (casualty_severity = 2) from the FactCasualties table.

```dax
CALCULATE(
[Total Casualties],
FactCasualties[casualty_severity] = 2
)
```

### Slight Casualties

**Display folder:** KPIs

Calculates the count of slight injuries (casualty_severity = 3) from the FactCasualties table.

```dax
CALCULATE(
[Total Casualties],
FactCasualties[casualty_severity] = 3
)
```

### Collisions by Vehicle Type

**Display folder:** Vehicle Analysis

Counts distinct collision indices from FactVehicles to analyze collisions by vehicle type.

```dax
DISTINCTCOUNT(FactVehicles[collision_index]
)
```

### Total Police Forces

**Display folder:** Geography

Counts distinct police forces recorded in the FactCollisions table.

```dax
DISTINCTCOUNT(FactCollisions[police_force]
)
```

### Highest Collision Police Force

**Display folder:** Geography

Identifies the police force with the highest collision volume across all forces.

```dax
VAR TopForce =
TOPN(
1,
ADDCOLUMNS(
ALL(DimPoliceForce[PoliceForce]),
"CollisionCount", CALCULATE(
[Total Collisions],
ALL(DimDate)
)
),
[CollisionCount],
DESC
)
RETURN
MAXX(
TopForce,
DimPoliceForce[PoliceForce]
)
```

### Authority Coverage %

**Display folder:** Geography

Percentage of collisions that have a local authority district recorded.

```dax
DIVIDE(
COUNT(FactCollisions[local_authority_district]),
COUNTROWS(FactCollisions)
)
```

### Police Force Coverage %

**Display folder:** Geography

Percentage of collisions that have a police force value recorded.

```dax
DIVIDE(
COUNT(FactCollisions[police_force]),
COUNTROWS(FactCollisions)
)
```

### Highest Police Force Casualties

**Display folder:** Geography

Identifies the police force with the highest casualty count.

```dax
VAR TopForceCasualties =
TOPN(
1,
VALUES(DimPoliceForce[PoliceForce]),
[Fatal Casualties],
DESC
)
RETURN
MAXX(
TopForceCasualties,
DimPoliceForce[PoliceForce]
)
```

### Urban Collisions

**Display folder:** Geography

Calculates collisions occurring in urban areas (urban_or_rural_area = 1).

```dax
CALCULATE(
[Total Collisions],
FactCollisions[urban_or_rural_area] = 1
)
```

### Urban Collision %

**Display folder:** Rates

Percentage of all collisions that occurred in urban areas.

```dax
VAR UrbanCollisions =
CALCULATE(
[Total Collisions],
DimUrbanRural[Location] = "Urban"
)
RETURN
DIVIDE(
UrbanCollisions,
[Total Collisions]
)
```

### Rural Collision %

**Display folder:** Rates

Percentage of all collisions that occurred in rural areas.

```dax
VAR RuralCollisions =
CALCULATE(
[Total Collisions],
DimUrbanRural[Location] = "Rural"
)
RETURN
DIVIDE(
RuralCollisions,
[Total Collisions]
)
```

### Urban Collision Insight

**Display folder:** Insights\Geography

Returns a text insight stating what percentage of collisions are urban.

```dax
VAR UrbanPct =
[Urban Collision %]
RETURN
"Urban roads accounted for "
& FORMAT(
UrbanPct,
"0.0%"
)
& " of all recorded collisions."
```

### Fatal Collision Rate

**Display folder:** Rates

Calculates the rate of fatal collisions relative to total collisions.

```dax
DIVIDE(
CALCULATE(
[Total Collisions],
FactCollisions[collision_severity] = 1
),
[Total Collisions]
)
```

### Most Common Weather

**Display folder:** Environmental

Identifies the weather condition associated with the highest number of collisions.

```dax
VAR TopWeather =
TOPN(
1,
VALUES(DimWeather[Weather]),
[Total Collisions],
DESC
)
RETURN
MAXX(
TopWeather,
DimWeather[Weather]
)
```

### Most Common Road Condition

**Display folder:** Environmental

Identifies the road surface condition associated with the highest number of collisions.

```dax
VAR TopRoadConditions =
TOPN(
1,
VALUES(DimRoadSurfaceConditions[RoadSurfaceConditions]),
[Total Collisions],
DESC
)
RETURN
MAXX(
TopRoadConditions,
DimRoadSurfaceConditions[RoadSurfaceConditions]
)
```

### Most Common Vehicle Category

**Display folder:** Vehicle Analysis

Identifies the vehicle category with the highest vehicle count.

```dax
VAR TopCategory =
TOPN(
1,
VALUES(DimVehicleType[VehicleCategory]),
[Total Vehicles],
DESC
)
RETURN
MAXX(
TopCategory,
DimVehicleType[VehicleCategory]
)
```

### Average Driver Age

**Display folder:** Vehicle Analysis

Calculates the average age of drivers involved in collisions.

```dax
AVERAGE(FactVehicles[age_of_driver])
```

### Average Vehicle Age

**Display folder:** Vehicle Analysis

Calculates the average age of vehicles involved in collisions.

```dax
AVERAGE(FactVehicles[age_of_vehicle]
)
```

### Casualty Fatality Rate

**Display folder:** Rates

Divides Fatal Casualties by Total Casualties to produce a fatality rate percentage.

```dax
DIVIDE(
[Fatal Casualties],
[Total Casualties]
)
```

### Collision Trend Insight

**Display folder:** Insights\Overview

Returns a text insight stating which year had the peak collision volume.

```dax
"Collision volumes peaked in "
& [Highest Collision Year]
& "."
```

### Slight Collision %

**Display folder:** Rates

Divides Slight Collisions by Total Collisions to produce a slight collision percentage.

```dax
DIVIDE(
[Slight Collisions],
[Total Collisions]
)
```

### Severity Insight

**Display folder:** Insights\Overview

Returns a text insight about the distribution of collision severities.

```dax
"Slight collisions accounted for "
& FORMAT(
[Slight Collision %],
"0.0%"
)
& " of all recorded collisions."
```

### Vehicle Category Insight

**Display folder:** Insights\Overview

Returns a text insight about which vehicle category had the most collisions.

```dax
[Most Common Vehicle Category]
& " were involved in the highest number of recorded collisions."
```

### Fatality Insight

**Display folder:** Insights\Overview

Returns a text insight about what percentage of casualties were fatalities.

```dax
"Fatal collisions represented "
& FORMAT(
[Fatality Rate],
"0.0%"
)
& " of all recorded casualties."
```

### Police Force Insight

**Display folder:** Insights\Geography

Returns a text insight about which police force had the highest collision volume.

```dax
[Highest Collision Police Force]
& " recorded the highest collision volume."
```

### Severity Colour

**Display folder:** Formatting

Returns a hex color code based on the selected severity level.

```dax
SWITCH(
SELECTEDVALUE(DimSeverity[Severity]),
"Fatal", "#B91C1C",
"Serious", "#FB923C",
"Slight", "#1E3A5F",
"#6B7280"
)
```

### Gender Colour

**Display folder:** Formatting

Returns a hex color code based on the selected gender.

```dax
SWITCH(
SELECTEDVALUE(DimGender[ReportingGender]),
"Unknown", "#B91C1C",
"Female", "#FB923C",
"Male", "#1E3A5F",
"#6B7280"
)
```

### Highest Collision Force Insight

**Display folder:** Insights\Geography

Returns a text insight about which police force had the highest collision count.

```dax
[Highest Collision Police Force]
&
" recorded the highest number of collisions."
```

### Highest Casualty Force Insight

**Display folder:** Insights\Geography

Returns a text insight about which police force had the highest casualty count.

```dax
[Highest Police Force Casualties]
&
" recorded the highest number of casualties."
```

### Urban Rural Insight

**Display folder:** Insights\Geography

Returns a text insight about the percentage of collisions occurring in urban areas.

```dax
FORMAT(
[Urban Collision %],
"0.0%"
)
&
" of recorded collisions occurred in urban areas."
```

### Highest Fatal Rate Force

**Display folder:** Geography

Identifies the police force with the highest fatal collision rate.

```dax
VAR ForceTable =
ADDCOLUMNS(
VALUES(DimPoliceForce[PoliceForce]),
"FatalRate", [Fatal Collision Rate]
)
VAR TopForce =
TOPN(
1,
ForceTable,
[FatalRate],
DESC
)
RETURN
MAXX(
TopForce,
DimPoliceForce[PoliceForce]
)
```

### Fatal Rate Insight

**Display folder:** Insights\Geography

Returns a text insight about which force had the highest fatal collision rate.

```dax
[Highest Fatal Rate Force]
&
" recorded the highest fatal collision rate."
```

### Weather Insight

**Display folder:** Insights\Environment

Returns a text insight about which weather condition had the most collisions.

```dax
[Most Common Weather]
&
" accounted for the highest number of recorded collisions."
```

### Road Surface Insight

**Display folder:** Insights\Environment

Returns a text insight about the most commonly recorded road surface condition.

```dax
[Most Common Road Condition]
&
" was the most commonly recorded road surface condition."
```

### Most Common Light Condition

**Display folder:** Environmental

Identifies the lighting condition associated with the highest number of collisions.

```dax
VAR LightTable =
SUMMARIZE(
ALL(FactCollisions),
DimLightConditions[Description],
"CollisionCount", DISTINCTCOUNT(FactCollisions[collision_index])
)
RETURN
MAXX(
TOPN(
1,
LightTable,
[CollisionCount],
DESC
),
DimLightConditions[Description]
)
```

### Light Condition Insight

**Display folder:** Insights\Environment

Returns a text insight about the most frequently recorded lighting condition.

```dax
[Most Common Light Condition]
&
" was the most frequently recorded lighting condition."
```

### Highest Fatal Speed Limit

**Display folder:** Environmental

Identifies the speed limit associated with the highest fatal collision rate.

```dax
VAR SpeedTable =
ADDCOLUMNS(
VALUES(FactCollisions[speed_limit]),
"FatalRate", CALCULATE(
[Fatal Collision Rate],
ALL(DimDate)
)
)
RETURN
MAXX(
TOPN(
1,
SpeedTable,
[FatalRate],
DESC
),
FactCollisions[speed_limit]
)
```

### Speed Limit Insight

**Display folder:** Insights\Environment

Returns a text insight about the speed limit with the highest fatal collision rate.

```dax
"The highest fatal collision rate occurred on "
&
FORMAT(
[Highest Fatal Speed Limit],
"0"
)
&
" mph roads."
```

### Environmental Key Findings

**Display folder:** Insights\Environment

Combines road surface severity and speed limit insights as key findings.

```dax
"• " & [Road Surface Severity Insight]
&
UNICHAR(10)
&
"• " & [Speed Limit Insight]
```

### Serious or Fatal Collisions

**Display folder:** Environmental

Calculates total collisions where severity is 1 (fatal) or 2 (serious).

```dax
CALCULATE(
[Total Collisions],
FactCollisions[collision_severity] IN {
1,
2
}
)
```

### Serious or Fatal Rate

**Display folder:** Rates

Divides Serious or Fatal Collisions by Total Collisions to produce a rate percentage.

```dax
DIVIDE(
[Serious or Fatal Collisions],
[Total Collisions]
)
```

### Highest Risk Road Surface

**Display folder:** Environmental

Identifies the road surface condition with the highest serious/fatal collision rate.

```dax
VAR SurfaceTable =
ADDCOLUMNS(
ALL(DimRoadSurfaceConditions[RoadSurfaceConditions]),
"RiskRate", CALCULATE([Serious or Fatal Rate]
)
)
RETURN
MAXX(
TOPN(
1,
SurfaceTable,
[RiskRate],
DESC
),
DimRoadSurfaceConditions[RoadSurfaceConditions]
)
```

### Highest Risk Road Surface Rate

**Display folder:** Environmental

Returns the numeric risk rate for the highest risk road surface.

```dax
VAR SurfaceTable =
ADDCOLUMNS(
ALL(DimRoadSurfaceConditions[RoadSurfaceConditions]),
"RiskRate", CALCULATE([Serious or Fatal Rate]
)
)
RETURN
MAXX(
TOPN(
1,
SurfaceTable,
[RiskRate],
DESC
),
[RiskRate]
)
```

### Road Surface Severity Insight

**Display folder:** Insights\Environment

Returns a text insight about which road surface has the highest serious/fatal collision proportion.

```dax
[Highest Risk Road Surface]
&
" recorded the highest proportion of serious and fatal collisions ("
&
FORMAT(
[Highest Risk Road Surface Rate],
"0.0%"
)
&
")."
```

### Police Force Key Findings

**Display folder:** Insights\Geography

Combines highest collision force, highest casualty force, urban/rural, and fatal rate insights.

```dax
"• " & [Highest Collision Force Insight]
&
UNICHAR(10) &
"• " & [Highest Casualty Force Insight]
&
UNICHAR(10) &
"• " & [Urban Rural Insight]
&
UNICHAR(10) &
"• " & [Fatal Rate Insight]
```

### Overview Key Findings

**Display folder:** Insights\Overview

Combines collision trend, severity, vehicle category, and fatality insights as overview findings.

```dax
"• " & [Collision Trend Insight]
&
UNICHAR(10)
&
"• " & [Severity Insight]
&
UNICHAR(10)
&
"• " & [Vehicle Category Insight]
&
UNICHAR(10)
&
"• " & [Fatality Insight]
```

### Most Common Driver Age Group

**Display folder:** Vehicle Analysis

Identifies the driver age group with the highest vehicle count.

```dax
VAR TopAgeGroup =
TOPN(
1,
VALUES(FactVehicles[driver_age_group]),
[Total Vehicles],
DESC
)
RETURN
MAXX(
TopAgeGroup,
FactVehicles[driver_age_group]
)
```

### Most Common Journey Purpose

**Display folder:** Vehicle Analysis

Identifies the most commonly recorded journey purpose.

```dax
VAR TopPurpose =
TOPN(
1,
VALUES(DimJourneyPurpose[Purpose]),
[Total Vehicles],
DESC
)
RETURN
MAXX(
TopPurpose,
DimJourneyPurpose[Purpose]
)
```

### Journey Purpose Insight

**Display folder:** Insights\Vehicle

Returns a text insight about the most commonly recorded journey purpose.

```dax
[Most Common Journey Purpose]
&
" was the most commonly recorded journey purpose."
```

### Average Driver Age Insight

**Display folder:** Insights\Vehicle

Returns a text insight about the average age of drivers involved in collisions.

```dax
"The average driver involved in a collision was "
&
FORMAT(
[Average Driver Age],
"0"
)
&
" years old."
```

### Male Drivers

**Display folder:** Vehicle Analysis

Calculates the count of male drivers involved in collisions.

```dax
CALCULATE(
[Total Vehicles],
DimGender[ReportingGender] = "Male"
)
```

### Male Driver Percentage

**Display folder:** Rates

Calculates the percentage of drivers who were male.

```dax
DIVIDE(
[Male Drivers],
[Total Vehicles]
)
```

### Gender Insight

**Display folder:** Insights\Vehicle

Returns a text insight about the percentage of male drivers in collisions.

```dax
FORMAT(
[Male Driver Percentage],
"0.0%"
)
&
" of recorded drivers involved in collisions were male."
```

### Vehicles Key Findings

**Display folder:** Insights\Vehicle

Combines vehicle category, driver age, age group, and gender insights as key findings.

```dax
"• " & [Vehicle Category Insight] &
UNICHAR(10) &
"• " & [Average Driver Age Insight]
&
UNICHAR(10) &
"• " & [Driver Age Insight]
&
UNICHAR(10) &
"• " & [Gender Insight]
```

### Driver Age Insight

**Display folder:** Insights\Vehicle

Returns a text insight about the most common driver age group in collisions.

```dax
"The highest number of drivers involved in collisions were aged "
&
[Most Common Driver Age Group]
&
"."
```

### Most Common Casualty Category

**Display folder:** Casualty Analysis

Identifies the casualty category with the highest casualty count.

```dax
VAR TopCategory =
TOPN(
1,
VALUES(DimCasualtyType[Casualty Category]),
[Total Casualties],
DESC
)
RETURN
MAXX(
TopCategory,
DimCasualtyType[Casualty Category]
)
```

### Casualty Category Insight

**Display folder:** Insights\Casualty

Returns a text insight about which casualty category was most common.

```dax
[Most Common Casualty Category]
&
" accounted for the highest number of recorded casualties."
```

### Most Affected Age Group

**Display folder:** Casualty Analysis

Identifies the age group with the highest number of casualties.

```dax
VAR TopAgeGroup =
TOPN(
1,
VALUES(FactCasualties[Casualty Age Group]),
[Total Casualties],
DESC
)
RETURN
MAXX(
TopAgeGroup,
FactCasualties[Casualty Age Group]
)
```

### Age Group Insight

**Display folder:** Insights\Casualty

Returns a text insight about the age group most affected by casualties.

```dax
"The highest number of casualties occurred within the "
&
[Most Affected Age Group]
&
" age group."
```

### Male Casualties

**Display folder:** Casualty Analysis

Calculates the count of male casualties from the FactCasualties table.

```dax
CALCULATE(
[Total Casualties],
DimGender[ReportingGender] = "Male"
)
```

### Male Casualty Percentage

**Display folder:** Rates

Calculates the percentage of casualties who were male.

```dax
DIVIDE(
[Male Casualties],
[Total Casualties]
)
```

### Male Gender Insight

**Display folder:** Insights\Casualty

Returns a text insight about the percentage of casualties who were male.

```dax
FORMAT(
[Male Casualty Percentage],
"0.0%"
)
&
" of recorded casualties were male."
```

### Slight Casualty Percentage

**Display folder:** Rates

Divides Slight Casualties by Total Casualties to produce a percentage.

```dax
DIVIDE(
[Slight Casualties],
[Total Casualties]
)
```

### Casualty Severity Insight

**Display folder:** Insights\Casualty

Returns a text insight about the proportion of slight casualties.

```dax
"Slight casualties accounted for "
&
FORMAT(
[Slight Casualty Percentage],
"0.0%"
)
&
" of all recorded casualties."
```

### Casualty Fatality Rate Insight

**Display folder:** Insights\Casualty

Returns a text insight about what percentage of casualties were fatal.

```dax
"Fatal casualties represented "
&
FORMAT(
[Casualty Fatality Rate],
"0.00%"
)
&
" of all recorded casualties."
```

### Casualty Key Findings

**Display folder:** Insights\Casualty

Combines casualty category, age group, male gender, severity, and fatality rate insights.

```dax
"• " & [Casualty Category Insight]
&
UNICHAR(10) &
"• " & [Age Group Insight]
&
UNICHAR(10) &
"• " & [Male Gender Insight]
&
UNICHAR(10) &
"• " & [Casualty Severity Insight]
&
UNICHAR(10) &
"• " & [Casualty Fatality Rate Insight]
isHidden
summarizeBy: sum
isNameInferred
sourceColumn: [Measure]
mode: import
source =
ROW(
"Measure", BLANK()
)
```
