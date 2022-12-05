### 8/15/2022 - 8/21/2022
onboarding

### 8/22/2022 - 8/28/2022
Weekly meeting, Draft plan, Contact initial data sources, Begin looking at new research

### 8/29/2022 - 9/4/2022
Weekly meeting, Contact new data sources, GitHub training, Established contact with NPS Hydrologist, UA ML/Hydro Author, ADEQ, USGS and FOSCR
Determined (likely) study location, Began Processing data for initial exploration (cleanup and merging files).

### 9/5/2022 - 9/11/2022
Migrated project plan and project to github. Performed data processing for the USGS flow file including time manipulation and null handling. Extremely overly complicated null handling. Performed data processing on the climate data and began visualization. Cleaned and attributed climate data.

### 9/12/2022 - 9/18/2022
Continued to find public data sources to increase the amount of environmental variables initially viewed, as per discussions with the NPS regional Hydrologist. Included data on el Nino/la Nina cycles, season, precipitation variables (previous 3, 7, and 30 days). Divided data into the test/train set. Continued visualizing the new variables and began working on corrplots. Still waiting on data from the Tousi et. al paper.

### 9/19/2022 - 9/25/2022
Finished merging all predictors with the coliform data, including spatial data - distance from the Sonoita input.  Continued to clean up null values. Began working on understanding the Tousi python code and getting it to function to function in RStudio.

### 9/26/2022 - 10/2/2022
Continued working on the Tousi code. Created classifiers (235 and 575 mpn). Continued to work towards understanding the Tousi python code. It functions, but only with the parameters given in the code for a single LR. The other LR comes up with similar (but unequal) values. I suspect it may be due to the difference in the accuracy levels of the reported hyperparameter tuners (ex. 11.301 vs 11.3). The code used to tune the hyperparameters was not given, so more investigation is required to determine how to continue with this data.

#### 10/3/2022 - 10/9/2022
Contacted Tousi and Duan to attempt to gain more insight into the code used for tuning the models. Contacted Roman-Palacios for project updates. Contacted DSI staff regarding hyperparameter tuning. Worked on learning the sklearn modules for the LR, RC and SVM modules. Modified SVM hyperparameter code to work with Tousi data. Cleaned up the commenting on the data processing R code. Began creating the python project for SKlearn modelling procedures. 

#### 10/10/2022 - 10/16/2022
Met with Roman-Palacios to establish a continued advising plan. Received hyperparameter code from Tousi and began attempting to replicate their processes with limited values for hyperparameter processing on the 126 data. Note, hyperparameters should match the emailed values from Tousi rather than the ones published in the paper. Full code was not published by the author and is omitted from the repo (published piece of code is included with licensing information). 

#### 10/17/2022 - 10/23/2022
Continued work on replicating the Tousi code and hyperparameter processing. Attempted to use a different method (SKlearn method) to achieve similar results from a different grid search technique but hit roadblocks with weighting parameters. Will continue work next week. Discussed migrating project to Quarto.

### 10/24/2022 - 10/30/2022
Reorganized files and consolidated the Tousi replication progress. Completed the Tousi replication and began using the Tousi code on the Santa Cruz 235 data. Continued to explore options for hyperparameter tuning.

### 10/31/2022 - 11/6/2022
Continued to attempt other models such as XGboost. Worked on determining the correct test and train set configuration to avoid overfitting the data.

### 11/7/2022 - 11/13/2022
Broke the models to look more into the questionably high accuracy. Transitioned to R for cross validating procedures and worked towards a 10-fold cross validation using SVM and XGB (the two models which significantly outperformed the others in last week's exploration). Continued to determine that XGboost continues to outperform other models, likely due to the model's ability to handle this itty bitty dataset.

### 11/14/2022 - 11/20/2022
Continued to work towards optimizing the XGBoost model. Re-created original model to account for data publishing lag and untrustworthy values in precipitation. Turns out if you hit the weather station with a vehicle, the weather station doesn't work as well. Luckily temperature readings are collision-resistant. Also began looking into automation of variables for realtime prediction.

### 11/21/2022 - 11/28/2022
Began work on automation. New code will scrape most-recent environmental data from the internet. Location still needs to be determined. If user input is required, may have to use something like Shiny to allow for interactivity, but would prefer to be avoided due to NPS restrictions on use. 

### 11/29/2022 - 12/5/2022
Found that shiny may be the only current option for publishing the model. Continued to alter model and interactive shiny app. Goal is to have users open to realtime predictions, but able to pick another date to see both past predictions and past true values.