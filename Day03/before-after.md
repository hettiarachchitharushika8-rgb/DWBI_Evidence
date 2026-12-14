# Day 3 -- Before and After Cleaning

**Lab:** Data Warehousing and Business Intelligence -- Cleanse and
Integrate  
**Component:** 4 -- Conformed enrollment file

## Before-and-after checks

\---

Check                         Before cleaning       After cleaning Where to find
it

\---

Rows                                       78                   73 Step 8

Repeated                                    5                    0 Steps 4 and 8
enrollments

Semester                                Check       2 standardized Step 5
spellings         `raw\["semester"].nunique()`   values: Semester 1
and Semester 2

Blank grades                               18        14 allowed, 4 Steps 2 and 9
missing in ended
terms

Grades outside    2 (including lowercase `b`)     1 (`Z`, flagged) Step 10
A to F

Credits outside                             2          2 (flagged) Step 10
15 or 20
---

> Note: The lab sheet gives the standardized semester count (2), but
> does not state the number of distinct raw semester spellings. Run
> `raw\["semester"].nunique()` in the notebook to obtain the exact
> before-cleaning count.

## PROVE IT output

``` text
raw file: 78
deduplicated: 73
join, registry not deduplicated: 77
inner join: 62
conformed file: (73, 24)
```

## Final dataset verification

``` text
(73, 24)
Unknown campus: 11
```

**Final deliverable:** `enrollments\_conformed.csv`  
**Expected location:** `work/day-3/`  
**Final size:** 73 rows and 24 columns.

