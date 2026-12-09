# Project Writeup

A semi-automated bash+python pipleine to regularly transform a messy SQLite database into a clean source of truth for an analytics team. The pipeline
* performs unit tests to confirm data validity
* writes human-readable errors to an error log
* checks and updates changelogs
* updates a production database with new clean data

### Scenario
A fictional online company Cademycode has a database of cancelled subscriber information that gets perioically updated from a variety of sources. They want to automate the process of transforming this messy database inot a clean table for their analytics team. The goal was to create a semi-automated data ingestion pipeline that checks for new data, automatically performs cleaning and transformation operations, runs unit tests to check data validity, and logs errors for human review.

### The Process
#### Inspecting and Transforming the Dataset
Several of the raw data tables had records with some missing data. Visualization indicated that most of the missing data was missing at random (MAR). Because this data was MAR and formed only a small percentage of the overall data, deletion seemed appropriate. Instead of fully deleting the missing rows, I separated rows with missing data into their own table. This way, an analytics team can inspect the missing data themselves if they want, and we can keep track of how much data is missing as the database was updated.

Some of the missing data was sttructurally missing, corresponding to students who never started any courses before cancelling their subscription. I handled these rows by intorducing a new category for those students, so an analytics team can easily study subscribers before making any use of the product.

In addition to the missing data, the student's contact information was stored in a dictionary, which needed to be converted to flat columns with correct data types.

Lastly, I added new columns to assist ana analytics team in filtering the suscriber population.

### Automation
Raw database is regularly updated with new long-term cancelations, so the transformations above need to be automated as much as possible. However, an automated data process also needs automated checks to prevent unwanted data updates.
Therefore, the cleaning and wrangling code needed to be wrapped in a python script to perform unit tests, log errors and track any features of potential concern.

The unit tests check
* if there are any updates to the database
* if there are any new rows with missing values in the updates
* if there are any full null rows in the updates.
* if the table schemas are the same as expected
* if al join keys are present between tables before joining

If the process passes all tests, I can be reasonably confident that the automated script willl operate as I expect from my Jupyter notebook, and the update can proceed. If not, then logged errors help me identify any unexpected changes to the database that my script wasn't designed to handle. Even if all unit tests are passed, the script still records data regarding missing records to the changelog for human review.

Lastly, I created a bash script to automate the process of
    1. Running the unit test and update script
    2. checking if the script found and made any updates.
    3. if so, moving the newly updated clean database to a production folder.