# Purpose and Need

How much data is in the TDM? If you put all the data from just one scenario run into MS Excel spreadsheet and printed it out on 8.5" x 11" paper and stacked it up, it would reach the height of a 46-story building. For reference, the Wells Fargo building is 26 stories.

So of course, either we need a very tall storage unit to store all this paper, or we need a highly-sophisticated modular app to display results and analysis in an easy-to-use way. Can you tell which one we picked?

# Download the vizTool

Go to the 'releases' section of the repository, and pick the version you wish to download.

# How to use the beta version with your v9.0.0 models

Version 9.1 is expected to prepare the data for this tool. Until then, contact Bill to get your data from your models into the correct format to be used in the tool.

# Wrap up items...

The following wrap-up items will be finished in Phase 1 of the vizTool:

**Documentation**
- User Guide

**Scenario Management**
- Create geojsons
- Populate scenarios and scenario trends jsons

**General**
- ~~Scenario selector enhancements~~ (DONE)
- Add segment summary geography: Truck Routes, freight corridors
- Add segment summary geography: RTP Projects GIS-ID (85-90% of projects).... SEGID, GISID, PROJECTID
- Add zone summary geography: Small Areas
- ~~vizMap: Fix popup~~ (DONE)
- vizMap: Fix percent change

**Road Segments**
- ~~Max V/C into Voyager~~ (DONE)

**Road Trends**
- ~~Vehicle-hours of delay~~ (DONE)
- ~~Centerline miles~~ (DONE)

**Transit Segments**
- Number of routes
- Buses per hour
- Travel speed
- Transit route name/filter enhancements

**Transit Trends**
- Travel time
- Transit route name/filter enhancements

**Zone Mode Person Trips**
- Add divide by functionality to get shares
- For auto trips, add filter for drive-alone, 2-people, 3+-people

**Access to Opportunity**
- ~~Add aggregation to multiple geographies~~ (DONE)
- Add vizTrends view

# Potential Items in Phase 2
- Transit stop map with boardings and alightings
- Ridership trends... different from boardings trends this would be trips-based

# Next Steps

Provide feedback... Consider yourself a beta tester.

Remember this is a data explorer... not an authoritative answer.

# What's New in v24.2.12
 - vizMap - Added title and text detailing selected filter options as subtitle to chart
 - Added hover info text above attribute selector
 - Put legend into collapsible widget

# What's New in v24.2.8
 - Equity Focus Areas added as aggregator in config.json and related geojsons
 - vizSidebar - added check/uncheck all toggle for checkbox filters with more than 5 options
 - vizSidebar - added subaggregator selection for long lists of aggregators
 - vizTrend - added chart mode option to pick values, percent change, or absolute change
 - vizTrend - added y-axis title to chart
 - vizTrend - added text detailing selected filter options as subtitle to chart
 - vizTrend - replaced district #s with names
 - Changed zonal city aggregation to CITY_UGRC (will replace in future)
 - Indented modes to reveal subtotal structure

# What's in v24.1
 - Roadway Segments (lanes, volumes, speeds, V/Cs)
 - Volume Trends (VMT, VHT)
 - Transit Segments (riders)
 - Boardings Trends (daily riders)
 - Zone Mode Share Person Trips
 - Zone Mode Share Person Trip Trends
 - Socioeconomics
 - Socioeconomic Trends
 - Access-to-Opportunities
