# Coliform / E. coli river prediction dashboard – Project Plan
Status: Continuous draft

Go over plan with Maliaca - and incorporate feedback (continuous)

## Make a plan for data storage. 
Data privacy issues - may not apply in this case, TBD
Best practices of data storage for University of Arizona. Will be different than feds. Confer with Maliaca or Christian.

## Gather data – begin emailing the week of 8/22/2022. May take a bit of time but can work with SODN data in the meantime.
### SODN - Sonoran Desert Network
Contact: Me
Years: 2012 - present
Sites: 1
Method: SM 9223B
Reporting: Have raw counts and mpn output
Data status: Public provisional
### FOSCR - Friends of the Santa Cruz
Contact: Connie Williams (Volunteer crew lead for public data collection)
Years: 2006 - present
Sites: 5
Method: SM 9223B from 2010 - present
Reporting:  MPN - will need to heavily pre-process this data due to mess columns in data entry.
Data status: TBD.
Notes: Connie has answered all questions. Direct to Megan Smart or John Light from ADEQ or USIBWC (International Boundary Water Commission). 
### AQEQ - Arizona Department of Environmental Quality
Contact: Megan Smart (coordinator for WaterWatch - CitSci program)
### IBWC - International Boundary and Water Comission 
Contact: John Light (Operations manager for Nogales Field Office USIBWC)
### USGS
Contact: Nick Paretti. 
Will need to decide on how many sites to look at.
Method currently unknown.
reporting currently unknown.
Data status: Public certified
Notes: States I should be using the USGS site. As per email on 8/26 - will help me pull data if needed.
### NPS Hydrologist – Salek
### NPS Tumacacori staff – Tony Palmer 

## Lit Review 
Complete the excel document indicating studies, success, variables and testing methods 
Speak with Jennifer Duan about her work on SVMS and sedimental e. Coli.

## Process data
  Look at SODN data (other data incorporated as appropriate when it is gathered)
### What data to use:
One site (Tumacacori), 10-15 years, 4 samples per year (each sample is the mean of 3 data points)
 We could use the raw data, which would be 12 per year.
### Clean data as appropriate.
### Verify measurements are within expected ranges
 Verify that measurements within a single “sample” are within expected variance (check for typos)
 Handle nulls
### Handle SODN codes (could not sample, dry, etc)
### Determine what to do with the data from when the nogales pipe burst (raw sewage input in the river for a few months  = noisy data that doesn’t help with what I want to do) maybe delete these samples?
See if the three samples on the same date are significantly close to one another.  Decide if these should be combined as mean for analysis or if raw data can be used
### Decide which stream gage to use
SODN will only have discreet measurements
USGS has awesome continuous data. May be more meaningful in the long run. Test USGS WaterData gage at Tubac.
Handle other data sources when they come in
### Check units – will they fit with my dataset
### Check locations – will they be applicable to the same (or a different) USGS gage location for correlative flow amount?
### Clean data as needed (see 2.a.ii)
 Ensure measurements as a whole are logically comparable to the SODN set before including in sample.
 
## Data exploration
What is the park service doing?
Ask about NPS research - David Toma, Salek or the Gloriette Creek study?
Is PCA relevant with this small of a dataset? Maybe for the initial look?
Would bootstrapping be appropriate?
Will need advice.
Possibly begin dashboard here?
Learn R coding dashboards.
Learn the not-shiny libraries (due to SODN restrictions) for interactive graphing procedure
Migrate to GitHub

## Find a hydrologist to advise on this. Possible options
### NPS - Regional Hydrologist Salek - 
has agreed to answer questions and provide feedback on this project. Salek had worked in the USFS land surrounding the study area for many years before becoming the NPS hydrologist and has increase knowledge of outer land use.
points from initial conversation: think about point an non-point sources, study area should begin with water between tucson and the NIWWTP/Sonoita Creek inputs in order to look at the same water.
### Other NPS contacts: 
Dave Toma or Kara Raymond.

## Perform analysis on cleaned data
Need extra help here when we get to it. I’d like to find a way to use the live USGS flow data to predict whether or not coliforms will be at a concerning level. Can it be done?
Hydro help
Maliaca
Christian

## Create public dashboard
Static or interactive timeline of concerning coliform levels.
New Product: Live updates using USGS water data- flag concerning timelines
Maybe just a dashboard with the timeline then a swim/no swim for prediction? 

## And Beyond!
Possibly look at other analytes
Arsenic in Camp Verde
Other?
A map of concerning analytes would be cool if looking at different locations. This would require careful data analysis at each site. Cannot be combined.
