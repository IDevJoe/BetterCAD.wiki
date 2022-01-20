The goal of the BetterCAD records lookup page is to look as if you were searching an actual records database. The results are encoded in a very specific way, which is meant to improve the speed at which one can do their job.

## Base encoding
This is the format in which all records searches will be displayed. It contains a timestamp of when the query was issued, what was queried, and what the database answered with.

```
% BETTERCAD RECORDS SEARCH
% GENERATED 2022-01-20T04:06:43Z

;; QUESTION SECTION

;; ANSWER SECTION

```

## Person Lookups
Person lookups will always contain basic information as well as any priors, current warrants, system alerts, and vehicles the person may own. Below is an example of the basic portion of a database answer.

```
FARMER,	STEVEN	(I/M)	1995-01-08
HAIR - PNK	EYES - GRY	HT - 64	WT - 341
ADDRESS - 78 FARMERS LN
DL/UNR - EXP	WL - R	BL - U	PL/P - S
!! DRIVERS LICENSE IS EXPIRED
!! WEAPONS LICENSE IS REVOKED
!! PILOTS LICENSE IS SUSPENDED
```

The first line contains the name, [race](https://github.com/IDevJoe/BetterCAD/wiki/Records-Lookup#race), [gender](https://github.com/IDevJoe/BetterCAD/wiki/Records-Lookup#race), and data of birth of for the person in question. Breaking down the example, Steven Farmer is an Indian Male (I/M) born on January 8th, 1995.

The second line contains the person's [hair color](https://github.com/IDevJoe/BetterCAD/wiki/Records-Lookup#hair-color), [eye color](https://github.com/IDevJoe/BetterCAD/wiki/Records-Lookup#eye-color), height, and weight. In this example, the person has Pink hair, Grey eyes, is 64in tall, and weighs 341lbs.

The third line contains the person's address.

The fourth line contains information about the person's licenses. [Driver's licenses](https://github.com/IDevJoe/BetterCAD/wiki/Records-Lookup#drivers-license-types) and [pilot's licenses](https://github.com/IDevJoe/BetterCAD/wiki/Records-Lookup#pilots-license-types) have several types, denoted with a slash. In this example, the person has an unrestricted driver's license which is expired (DL/UNR - EXP), a revoked weapons license (WL - R), no obtained boating license (BL - U), and a private pilot's license which was suspended (PL/P - S). ([See License Statuses](https://github.com/IDevJoe/BetterCAD/wiki/Records-Lookup#universal-license-statuses))

All additional lines which begin with `!!` are alerts pertaining to the person's license.

## Codes

### Race
- W - White
- I - American Indian of ALaskan Native
- A - Asian of Pacific Islander
- B - Black

### Hair Color
- BLD - Bald
- BLK - Black
- BLN - Blond or Strawberry
- BLU - Blue
- BRO - Brown
- GRY - Gray or Partially Gray
- GRN - Green
- ONG - Orange
- PNK - Pink
- PLE - Purple
- RED - Red or Auburn
- SDY - Sandy
- WHI - White

### Eye Color
- BLK - Black
- BLU - Blue
- BRO - Brown
- GRY - Gray
- GRN - Green
- MAR - Maroon
- PNK - Pink
- HAZ - Hazel
- MUL - Multicolored

### Driver's License Types
- UNL - Unlicensed 
- L - Leanrers
- P - Provisional
- UNR - Unrestricted
- C - Commercial

### Pilot's License Types
- U - Unlicensed
- P - Private
- C - Commercial

### Universal License Statuses
- U - Unlicensed
- V - Valid
- S - Suspended
- R - Revoked