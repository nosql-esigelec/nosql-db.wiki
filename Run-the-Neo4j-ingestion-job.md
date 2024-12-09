# Import configuration data of the app to Neo4j

### Navigate to the ingestion section

```bash
cd api/v1/src/db/ingestion/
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