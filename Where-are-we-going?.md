#Here is a semi-structured brain dump of future steps:

##Features
- [ ] It would be cool to extract resources which would each take in a date (`ddmmyyyy`) and return a `.csv` file of that day's usage. We need to determine how they would signal to `Meteorologica` that they had finished writing to the file. Perhaps they could move it to a directory, or signal with an HTTP request. This way we could extract the GCP, Azure, and AWS clients as separate repos with binaries to generate. This would also allow future resources to be added easily, such as a Pagerduty resource to track spending.
- [ ] Each usage should return `Daily Normalized Usage` instead of `Monthly Normalized Usage`


##Performance
- [ ] It would be neat to use streams of data to read from the csv and write to the database instead of doing it in large blocks

##Configuration
- [ ] merge flags with configuration struct to cleanup startup
- [ ] read db credentials from environment variables
- [ ] `last-job-ran` should be stored and retrieved from database
- [ ] use `$PORT` environment variable

##Testing
- [ ] backfill pending tests
- [ ] add integration tests
- [ ] test database locally (and migrations)
- [ ] rename database lock to be more robust (look into this)
- [ ] explore best data types for database columns

#Micro-Services

###0. Billing Service
This service is this repo (`Meteorologica`) and serves to populate the `billing` table each day with new data about usage and costs associated with given resources.

###1. Admin Service
This service regularly pulls data from the Allocations API and populates a database `teams` table with id, project name, CL/LL, PM Director, PM, and emails.

###2. Account Signup
This service provides a form for users to request new accounts. They provide given information such as project name. This will get generated in an `accounts` table in the database with a generated quota based on number of CF instances. The row will be linked with the `teams` table. The service will also generate a Zendesk ticket for the admins to create the account.

###3. Alerts Service
This service pulls information from the `teams`, `accounts`, and `billing` tables to determine where a team is compared to its generated quotas. It then sends email alerts at the configured times to the relevant people as to replace the existing alerting tool.

###4. Visualization Service
This service provides a web portal to view data over time by certain TBD parameters.