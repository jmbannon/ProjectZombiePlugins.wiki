This file documents all WorldGuard regions that spawn MythicMobs, and categorizes clusters of regions that associate with a certain landmark of the map.

- [Spawning Areas](#spawning-areas)
  * [North Pass (NP*)](#north-pass--np--)
  * [University (UNI*)](#university--uni--)
  * [Airport (AIR*)](#airport--air--)
  * [City (CITY*)](#city--city--)
  * [Remote (R*)](#remote--r--)
- [Adding Spawn Points](#adding-spawn-points)
  * [Naming Convention](#naming-convention)
  * [Documentation](#documentation)
- [Spawn Areas/Points](#spawn-areas-points)
  * [North Pass](#north-pass)
  * [University](#university)
  * [Airport](#airport)
  * [City](#city)
  * [Remote](#remote)

# Spawning Areas

Each spawning area contains an ID used to denote information regarding the area. Most areas use the ID to denote difficulty, descending i.e. NP0 would spawn the most difficult mobs in all NP* regions.

## North Pass (NP*)
All regions surrounding the western mountain town Northpass. Most regions are building interiors and surrounding outskirts. This area will be the first area players encounter zombies.

## University (UNI*)
All regions surrounding the main university campus. With this spawn area bordering the Airport (one of the hardest areas in the game), difficult mobs will spawn here, though not nearly as powerful as Airport spawns.

## Airport (AIR*)
All regions surrounding the airport, borderlining with college regions and western mountains. The inner Airport regions should contain some of the most powerful mobs in the game.

## City (CITY*)
Most regions east of the river that splits between the outer city and the train station. The most difficult section of the area is south-east of the city, known as the area farthest away from the forest and mountains. City regions with a farther distance from the south-east region should decline in difficulty.

## Remote (R*)
This is the most unique spawn area of them all. Remote represents all regions that would ever contain animal spawns. It is named Remote because these regions are situated far from the main centers of population. Entries are ordered by most remote from populated zombie areas.

# Adding Spawn Points

For every spawn point you add, you must add it to this wiki under the region name it belongs to and execute the required commands.

## Naming Convention
All spawn point names should be in the form of
```xml
<spawner_name> = <n*>__<region_name>__<descriptor>
```
Where
- **spawner_name**
  - The name of the MythicMobs spawn point (which needs to follow the format!)
- **n***
  - Spawn area ID of the spawn point.
- **region_name**
  - Name of the region the spawn point resides in. If there are overlapping regions, choose the most suiting region for the spawner i.e. choose city_mall over city_base
- **descriptor**
  - At most two words that describe the location of the spawner in underscored format.
    - If there is a single spawn point within a region and the region name describes your spawn point location, leave the descriptor blank.
      - i.e. np0__remote_northpass_cabin1
    - If there are multiple spawn points in a single region and the region name describes the spawn point location, use the descriptor as an incrementing counter for number of spawn points.
      - i.e. np0__remote_northpass_gas__1, np0__remote_northpass_gas__2 to represent two spawn points in the North Pass gas station.
    - If there are multiple spawn points in the same region or skyscraper, append a unique number at the end of the descriptor.
      - i.e. city1__city_base_hotels__hilton1 to represent a spawn point in the Hilton Hotel, 1st floor.
      - i.e. city1__city_base_hotels__hilton2_1, city1__city_base_hotels__hilton2_2 to represent two spawn points in the Hilton Hotel, 2nd floor.

## Required Commands
Lists all the commands required to add a spawn point.
```xml
/mm s create <spawner_name> BasicAggro                     # Creates the MM spawn point and sets the mob type to BasicAggro. 
/mm s set <spawner_name> activationrange <range0>          # Range players must be in for the mob spawner to activate.
/mm s addcondition <spawner_name> playernotwithin <range1> # Range players must be away from the spawner for for it to activate. <range1> should ALWAYS be LESS than <range0> by at least 15.
```

Before setting any ranges, you can check the distance between you and all nearby spawn points with the following command:
```xml
/mm s listnear <range>
```
When setting ranges it's highly recommended to think through the following player perspectives:
- If I'm a sniper, I shouldn't see zombies 'pop-up' when they spawn. (activationrange)
- If I'm walking around and am in activation range, it should be likely I will encounter those mobs. Like walking past a skyscraper, I shouldn't spawn mobs 8 stories higher than me. (activationrange)
- If I've cleared the entire area of mobs, I should be able to loot the area and not worry about mobs spawning right next to me. (playernotwithin)

# Spawn Areas/Points 
All entries are in the form of
```xml
- Spawn Area ID <n*>
  - WorldGuard region name <region name>
    - Spawn point description <descriptor> (If the spawner name does not have a <descriptor> denote this value with `<>`)
      - Spawner name (invisible ArmorStand mob name)
```


## North Pass
  Region names are ordered by most difficult, descending.

- NP0
  - remote_northpass_gas
    - store
    - garage
  - remote_northpass_lodge
    - downstairs_lobby
    - upstairs_lobby
    - 1
    - 2
    - 3
    - 4
    - 5
    - 6
    - 7
    - 8
    - 9
  - remote_northpass_church
    - entrance
    - podium
  - remote_northpass_riverhouse
    - downstairs
    - upstairs
    - upstairs_deck
  - remote_dam
    - ground_entrance
    - east_generator
    - west_generator
    - main_hallway
    - security_room
    - kitchen
    - stairwell
  - remote_dam_walk
    - east
    - middle
    - west
- NP1
  - remote_northpass_cabin1
    - <>
  - remote_northpass_cabin2
    - <>
  - remote_northpass_cabin3
    - <>
  - remote_northpass_cabin4
    - <>
  - remote_northpass_cabin5
    - <>
  - remote_northpass_cabin6
    - <>
  - remote_northpass_cabin7
    - <>
  - remote_northpass_cabin8
    - <>
  - remote_northpass_house1
  - remote_northpass_house2
  - remote_northpass_house3
  - remote_northpass_house4

## University
Entries are ordered by most difficult, descending.

- UNI0
  - college_campus
  - college_power
- UNI1
  - college_suburbs
  - city_suburbs
  - ski_resort
  - city_canterwood
- UNI2
  - city_hill
- UNI3
  - city_slopes


## Airport
  Entries are ordered by most difficult, descending.

- AIR0
  - airport
  - airport_old
  - airport_runway
- AIR1
  - airport_coast_road
- AIR2
  - airport_runway_mtns

## City
  Groups are ordered by most difficult (T0, T1, ...).
  Entries are ordered north to south descending.

- CITY0
  - city_base_auditorium
  - city_base_waterfront
  - city_base_stadium
- CITY1
  - city_base_zoo
  - city_base_inner1
  - city_base_inner2
  - city_base_hotels
- CITY2
  - city_base_museum
  - city_park_outskirt
  - city_park_district
- CITY3
  - city_old
  - city_bank
  - city_orig
  - city_minetech
- CITY4
  - city_edge
  - city_mall
- CITY5
  - city_edge
  - city_historic
  - city_loading_dock

## Remote
Ordered by furthest distance away from the city, descending, thus harboring more wildlife.

- R0
  - remote_wild
- R1
  - remote_outskirts
- R2
  - remote_cross
- R3
  - remote_rural
- R4
  - airport_mtns
  - city_satellites
- R5
  - airport_woods
  - city_slopes
  - city_coal
- R6
  - college_woods
  - ski_woods
  - city_woods