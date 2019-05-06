Following is the list of all the reports provided - 

1. [All Children](https://github.com/OpenCHS/jss/wiki/Metabase-Report#all-children)

2. [Due Visits](https://github.com/OpenCHS/jss/wiki/Metabase-Report#due-visits)

3. [Faltering Children](https://github.com/OpenCHS/jss/wiki/Metabase-Report#faltering-children)

4.  [List of Children - weight not taken](https://github.com/OpenCHS/jss/wiki/Metabase-Report#line-list-of-children---weight-not-taken)

4. [New children enrolled in Phulwari  in a month](https://github.com/OpenCHS/jss/wiki/Metabase-Report#new-children-enrolled-in-phulwari--in-a-month)

5. [Phulwari child weight gain (Enrolled Children)](https://github.com/OpenCHS/jss/wiki/Metabase-Report#phulwari-child-weight-gain-enrolled-children)

6. [Population Standard](https://github.com/OpenCHS/jss/wiki/Metabase-Report#population-standard)

7. [Sync Report](https://github.com/OpenCHS/jss/wiki/Metabase-Report#sync-report)

8. [Weight for Age Grade - Phulwari Children](https://github.com/OpenCHS/jss/wiki/Metabase-Report#weight-for-age-grade---phulwari-children)

## All Children

**Purpose of the report:** 

The purpose of this report is to have all the information about all the children in the system(Enrolled in Phulwari, Exited from Phulwari, Registered in the system but not enrolled in the Phulwari yet).

**Title of Report in Metabase**: [All Children](https://reporting.openchs.org/question/143)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|Name|Name of Child|
|Age|Age of Child|
|Registration Date|Date of registration in the system for Child|
|Enrolment Date|Date of enrolment in Phulwari for the child (This will be empty if the child never got enrolled in the Phulwari)|
|Exit Date|Date when the child got exit from Phulwari(This date will be empty if the child is still in the Phulwari or never got enrolled in any Phulwari)|
|Catchment|Name of Chatchment|
|Village|Name of Village of Phulwari |
|Phulwari|Name of Phulwari where the child is enrolled|
|Gender|Gender of Child|
|Time since enrolment|How many months/year back child got enrolled in the phulwari|
|Visit done|How many GMP visits are done for the child till now|
|Age>=6 months|(Yes or No) If the age of the baby is 6 months or more |
|First Weight|First weight taken for the child|
|First WFA grade|First WFA grade for the child|
|Last weight|Last weight taken for the child|
|Last WFA grade|Last WFA grade for the child|
|IndividualId|System ID|

**Filters:** 

No Filter

**Logic for data:** 

This report has the list of all the children that are in the Phulwari program at any point of time or even got registered in the system(baseline is done but not enrolled in Phulwari).

## Due Visits

**Purpose of the report:** 

The purpose of this report is to provide a list to user with all the children for them any visit is due(GMP or Albendazole).

**Title of Report in Metabase**: [Due Visits](https://reporting.openchs.org/question/291)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|Name|Name of Child|
|Age|Age of Child|
|Enrolment Date|Date of Enrolment of child in the Phulwari|
|Catchment|Name of Catchment|
|Village|Name of Village of Phulwari|
|Phulwari|Name of Phulwari the child is associated to|
|Gender|Gender of Child|
|Visit Type|Type of visit due(Albendazole/Anthropometry Assessment)|
|Visit Name|Name of the visit due(Albendazole AUG/Albendazole FEB/Anthropometry Assessment) |
|IndividualId|Syatem ID|

**Filters:** 

Visit Type: User can filter based on which visit is scheduled for the children.

**Logic for data:** 

It takes all the cases that are due for any visit(Monthly GMP or Albendazole) as of the date.

## Faltering Children

**Purpose of the report:** 

Purpose of the report is to have a list of all the falter children between two given dates. 

**Title of Report in Metabase**: [Faltering Children](https://reporting.openchs.org/question/199)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|Cathment|Name of Catchment|
|Village|Name of Village of Phulwari|
|Phulwari|Name of Phulwari where the child is enrolled|
|Full Name|Name of the child|
|Age|Age of the child|
|Gender|Gender of the child|
|Father's Name|Name of Father of the Child|
|Recent Encounter date|Date of recent visit done|
|Recent WFA grade|WFA grade of the child in recent visit|
|Recent WFA Zscore|WFA Zscore of the child in recent visit|
|Recent WFA status|WFA status of the child in recent visit|
|Enrolment Date|Date of enrolment of the child in the system|
|Time since Enrolment|For how many months/years child is enrolled in the Phulwari|
|IndividualId|SystemId|

**Filters:** 

Start Date and End Date: Date range in which the user wants to see the faltering children.

Catchment name: User can filter the cases based on which catchment they belong to.

**Logic for data:** 

This report picks all the cases that were marked as Falter during the last Anthropometry Assessment visit in the given date range.

## Line list of children - weight not taken

**Purpose of the report:** 

This report is to get all the children list who have not weighed since a given date. For example: List of all the children whose weight has not taken since 01-Jan-19.

**Title of Report in Metabase**: [Line list of Children - weight not taken](https://reporting.openchs.org/question/280)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|Catchment|Name of catchment|
|Village|Name of the village of Phulwari|
|Phulwari|Name of Phulwari of the child |
|Full Name|Name of Child|
|Mother's Name|Name of the mother of child|
|Father's Name|Name of the father of child|
|DOB|Date of birth of child|
|Age|Age of child|
|Gender|Gender of child|
|Last weight taken date|Date when the last time weight was taken for the child|
|Time since last weight taken|Time in months since the weight was taken for the last time for the child|
|Registration Date|date of registration of child|
|Enrolment Date|date of enrolment of the child in Phulwari|
|IndividualId|Syatem Id|

**Filters:** 

Catchment name: User can filter by the name of Catchment.

Start Date: This is the date since when user wants to know, the weight has not been taken for the children. This is a mandatory filter. User needs to select the date to see the data.

**Logic for data:** 

This report takes all the cases where the weight has not been taken since the `Start date` from the filter.

## New children enrolled in Phulwari  in a month

**Purpose of the report:** 

This report shows all the new enrolment done in any Phulwari in a given month.

**Title of Report in Metabase**: [New children enrolled in Phulwari in a month](https://reporting.openchs.org/question/150)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|Catchment|Name of Catchment|
|Phulwari|Name of Phulwari where the child is enrolled|
|Name of Individual|Name of the Child|
|Mother's Name|Name of the mother of child|
|Father's Name|Name of the father of child|
|DOB|Date of Birth of child|
|Enrolled On|Date of enrolment of the child in Phulwari(OpenCHS system)|
|Age at Enrolment|Age of child at the time of enrolment|
|First Height|Height of child at the time of the first Anthropometry assessment|
|First Weight|Weight of child at the time of the first Anthropometry assessment|
|Exit Date|Date of exit (when the child got exited from the phulwari)|
|IndividualId|System Id|

**Filters:** 

Start Date and End Date: Select the start of month and end of the month in which the user wants to see the newly enrolled children.

**Logic for data:** 

This report takes the list of children that are enrolled in the `selected month` from the filter.

## Phulwari child weight gain (Enrolled Children)

**Purpose of the report:** 

This report is for tracking the weight gain of children enrolled in Phulwari.

**Title of Report in Metabase**: [Phulwari child weight gain (Enrolled Children)](https://reporting.openchs.org/question/162)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|Catchment|Name of Catchment|
|Village|Name of Village of Phulwari|
|Phulwari|Name of Phulwari of Child|
|Name|Name of Child|
|Age|Age of Child|
|DOB|Date of Birth of child|
|Gender|Gender of Child|
|Registration Date|Date of registration of the child in the system|
|First Weight|First weight taken in the `selected date range`|
|Recent Weight|Most recent weight taken in the `selected date range`|
|Last Weight taken on|Date of last weight|
|Weight Gain|Recent weight - First weight|
|First WFA Grade|First WFA Grade in the `selected date range`|
|Recent WFA Grade|Recent WFA grade in the `selected date range`|
|First WFA Zscore|First WFA Zscore in the `selected date range`|
|Recent WFA Zscore|Recent WFA Zscore in the `selected date range`|
|First WFA Status|First WFA Status in the `selected date range`|
|Recent WFA status|Recent WFA status in the `selected date range`|
|Enrolment Date|Date of enrolment in the Phulwari program|
|Time since enrolment|Time in month/year since enrollment|
|IndividualId|Syatem Id|

**Filters:** 

Start Date and End date: Select the start and end date in which the user wants to see the weight gain for children.

Catchment: User can filter by catchments name.

**Logic for data:** 

This report takes the list of children that are in the system in the `selected date range` from the filter and shows their weight gain during the `selected date range`.

## Population Standard

**Purpose of the report:** 

**Title of Report in Metabase**: [Population Standard](https://reporting.openchs.org/question/156)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|Age Group|Age group of children in months(0-6/6-12/12-18 etc.)|
|Total|Total children enrolled in that age group|
|< -3SD||
|< -2SD||
|Mean||
|SD||

**Filters:** 

Catchment:

As of Date:

At least enrolled for (months):

**Logic for data:** 

## Sync Report

**Purpose of the report:** 

This report provides the data for each user that how much encounters/ enrolments/ registration they have synced from their devices.

**Title of Report in Metabase**: [Sync Report](https://reporting.openchs.org/question/181)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|UserID|Id of the user, this is username using this username user logs in the system|
|Individuals|Number of individual registrations synced|
|Enrolments|Number of enrolments synced|
|Encounters|Number of encounters synced|

**Filters:** 

Start Date and End date: Select the start and end date in which the user wants to see the sync status of users of their organisation.

**Logic for data:** 

This report calculates the data of individual reg, program enrolment and total encounter synced in the `selected date range`.

## Weight for Age Grade - Phulwari Children

**Purpose of the report:** 

This report gives a consolidated number of total children in Phulwari and their weight grade.

**Title of Report in Metabase**: [Weight For Age Grade-Phulwari Children](https://reporting.openchs.org/question/201)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|Catchment|Name of catchment|
|Village|Name of Village of Phulwari|
|Phulwari|Name of Phulwari of child|
|Grade 1|Total number of children in Grade 1|
|Grade 2|Total number of children in Grade 2|
|Grade 3|Total number of children in Grade 3|
|Weight not Taken|Total number of children, whose weight has not been taken in the selected date range|
|Total|Toatl number of children enrolled in the Phulwari|

**Filters:** 

Select period: User can filter the date with the selected time period.

Catchment: User can filter the data by the catchment.

**Logic for data:** 

This report takes the data of all the children enrolled in the Phulwari in the selected period. and show the count based on their weight grade. 