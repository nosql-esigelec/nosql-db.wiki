# Ingest Data in Neo4j

### Navigate to you project repo
Make sure you already applied this command to set a gocod as a remote repo:
```bash
git remote add gocod https://<token>@github.com/nosql-esigelec/gocod.git
```
> Be sure you're using the right **token** value

### Get the data and job from Gocod

```bash
git fetch gocod main
git checkout FETCH_HEAD -- api/v1/src/db/ingestion/
```
> ### Make sure to set your Noe4j credentials in your .env(not the instructor one's).
Check if you have the right data using the command:
```bash
tree api/v1/src/db/ingestion/
```
The results should look like this:
```bash
.
├── data
│   ├── __init__.py
│   ├── options.py
│   ├── projects.py
│   ├── questions.py
│   ├── sections.py
│   └── templates.py
└── job.py
```
### Import the data 
From the project root location, run the command
```bash
PYTHONPATH=$(pwd)/api/v1 python3 api/v1/src/db/ingestion/job.py
```