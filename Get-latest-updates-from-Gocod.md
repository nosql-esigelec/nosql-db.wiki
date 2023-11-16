# Guide for updating repositories with specific files

## Objective

This guide will walk you through the process of updating your local Git repository with specific files from a main repository. This is useful when you need to get the latest updates or specific files from the main repository without merging the entire branch.

## Steps to Follow

### 1. Navigate to your team project

```bash
cd sprint1-team-name
```

### 2. Add the Main Repository as a Remote

Add the GoCod main repository as a remote repository. This allows you to fetch changes from it.

```bash
git remote add gocod https://<token>@github.com/nosql-esigelec/gocod.git
```

### 3. Fetch changes from the Main Repository

Fetch the changes from the `main` branch of the main repository without merging them into your local branch.

```bash
git fetch gocod main
```

### 4. List updated files

List the files that have been updated in the main repository since your last update.

```bash
git diff --name-only FETCH_HEAD $(git write-tree)
```

### 5. Check out specific files or directories

Update your local repository with specific files or directories from the main repository. For example, to update the `sprints` directory:

```bash
git checkout FETCH_HEAD -- sprints
```
Replace `sprints` with the path of the file or directory you want to update.

**To pull the sprint 2 resources apply this command**
```bash
git checkout FETCH_HEAD -- pytest.ini sprints api/v1/src/db/neo4j_db.py api/v1/src/models api/v1/src/routers/sections.py api/v1/src/services/sections_service.py api/v1/src/utils api/v1/tests/crud/test_crud_neo4j.py api/v1/tests/services/test_section_service.py api/v1/tests/routes/test_section_routes.py
```
**To pull the sprint 2 ingestion job apply this command**
```bash
git checkout FETCH_HEAD -- pytest.ini sprints api/v1/src/db/ingestion/
```
**To pull the sprint 2 Project and Template Service's Test**
```bash
git checkout FETCH_HEAD -- api/v1/tests/services/test_project_service.py api/v1/tests/services/test_template_service.py
```




