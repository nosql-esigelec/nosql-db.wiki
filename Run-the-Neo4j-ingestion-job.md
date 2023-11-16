# Ingest Data in Neo4j

### Get the data and job from Gocod

```bash
git fetch gocod main
git checkout FETCH_HEAD -- api/v1/src/db/ingestion/
```
> ### Make sure to set your Noe4j credentials in your .env(not the instructor one's).

### Import the data 
From the project root location, run the command
```bash
PYTHONPATH=$(pwd)/api/v1 python3 api/v1/src/db/ingestion/job.py
```