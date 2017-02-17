- [Overview](#overview)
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
    + [NP0](#np0)
    + [NP1](#np1)
  * [University](#university)
    + [UNI0](#uni0)
    + [UNI1](#uni1)
    + [UNI2](#uni2)
    + [UNI3](#uni3)
  * [Airport](#airport)
    + [AIR0](#air0)
    + [AIR1](#air1)
    + [AIR2](#air2)
  * [City](#city)
    + [CITY0](#city0)
    + [CITY1](#city1)
    + [CITY2](#city2)
    + [CITY3](#city3)
    + [CITY4](#city4)
    + [CITY5](#city5)
  * [Remote](#remote)
    + [R0](#r0)
    + [R1](#r1)
    + [R2](#r2)
    + [R3](#r3)
    + [R4](#r4)
    + [R5](#r5)
    + [R6](#r6)

# Overview

This file documents all WorldGuard regions that spawn MythicMobs, and categorizes clusters of regions that associate with a certain landmark of the map.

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
Remote regions are areas that contain enough forest to sustain wildlife, ranging from rabbits to bears. Most of these regions are fairly large and reside west of the map.

# Adding Spawn Points
## Naming Convention
All spawn point names should be in the form of
```xml
<n*>__<region_name>__<descriptor>
```
Where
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

## Documentation
For every spawn point you add, you must add it to this wiki under the region name it belongs to.

# Spawn Areas/Points 

## North Pass
  Region names are ordered by most difficult, descending.

### NP0
- remote_northpass_gas
    - np0__remote_northpass_gas__1
- remote_northpass_lodge
- remote_northpass_church
- remote_northpass_riverhouse
- remote_dam
- remote_dam_walk

### NP1
- remote_northpass_cabin1 (near N0)
- remote_northpass_cabin2..8
- remote_northpass_house1..4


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

### UNI3
- city_slopes


## Airport
  Entries are ordered by most difficult, descending.

### AIR0
- airport
- airport_old
- airport_runway

### AIR1
- airport_coast_road

### AIR2
- airport_runway_mtns


## City
  Groups are ordered by most difficult (T0, T1, ...).
  Entries are ordered north to south descending.

### CITY0
- city_base_auditorium
- city_base_waterfront
- city_base_stadium

### CITY1
- city_base_zoo
- city_base_inner1
- city_base_inner2
- city_base_hotels

### CITY2
- city_base_museum
- city_park_outskirt
- city_park_district

### CITY3
- city_old
- city_bank
- city_orig
- city_minetech

### CITY4
- city_edge
- city_mall

### CITY5
- city_edge
- city_historic
- city_loading_dock


## Remote
This is the most unique spawn area of them all. Remote represents all regions that would ever contain animal spawns. It is named Remote because these regions are situated far from the main centers of population. Entries are ordered by most remote from populated zombie areas.

### R0
- remote_wild

### R1
- remote_outskirts

### R2
- remote_cross

### R3
- remote_rural

### R4
- airport_mtns
- city_satellites

### R5
- airport_woods
- city_slopes
- city_coal

### R6
- college_woods
- ski_woods
- city_woods