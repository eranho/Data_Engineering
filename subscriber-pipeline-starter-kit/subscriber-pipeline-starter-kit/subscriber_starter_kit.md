# Subscriber Pipeline Stater Kit Project

This repostory contains code for Subscriber Pipeline Stater Kit Project.

## Project Description
A semi-automated bash+python pipeline to regularly transform a messy Sqlite DB into a clean source of truth for analytics team.

The pipline
* Performs unit tests to confirm data validity
* Writes human-readable errors to an error log
* Automatically checks and updates changelogs
* Updates a production database with new clean data.

Find an exporatory Jupyter notebook [C:\Users\Admin\Desktop\Project_DE\Codeacademy\subscriber-pipeline-starter-kit\subscriber-pipeline-starter-kit\cleansed_data.py] and acompanying write up.

### Instructions
This repository is set up as though the scripts have never been run. To run,
1. Run automated_script.sh and follow the prompts
2. If prompted, automated_script.sh will run dev/cleanse_data.py , which runs unit tests and data cleaning functions on dev/ademycode.db
3. if cleanse_data.py runs into any errors during unit testing, it will raise an exception, log the issue and terminate.
4. Otherwise, cleanse_data.py will update clean database and csv with any new records
5. After successful update, the number of new records and other update data will be written to dev/changelog.md
6. automated_script will check changelog to see if there are updates.
7. If so, automated_script will request permission to overwrite production database.
8. If the user permits, automated_script will copy updated database to production.

If you follow these instructions, the script will run on initial dataset in dev/cademycode.db. To test running the script on updated database, change the name of dev/cademycode_updated.db to dev/cademycode.db

## Folder Structure
* automated_script.sh : bash script to handle running the data cleanser and moving files to /prod

### dev
* changelog.md : automaticaaly updated with each run, logs new records and tracks missing ata
* cleanse_data.py: runs unit tests and data cleansing on cademycode.db
* cleanse_data_db.log: log of errors encountered during python script execution
* cademycode_cleansed.db: output from cleanse_data.py that contains 2 tables
    * aggregated_cademycode: table with joined data from cleaned version of the 3 cademycode.db tables
    * missing_data: table containing incomplete data that could not be imputed or assumed
* cademycode.db: contains the raw data from 3 tables:
    * cademycode_students
    * cademycode_student_jobs
    * cademycode_courses
* cademycode_updated: updated version of cademycode.db for testing the update process

### Pro
* changelog.md: automated_script.sh will copy from /dev when updates are approved
* cademycode_cleansed.db: automated_script.sh will copy from /dev when updates are approved
* cademycode_cleansed.csv: CSV version of the clean table, overwritten upon update.

- **article.md**: overview of the process of developing these scripts.
- **subscriber_pipeline.ipynb**: Jupyter notebook containing discovery pase of this project: loading, inspecting, transforming.
