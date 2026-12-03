# JobPilot AI -- Job Application Tracker

A modular Python Flask and SQLite web application for organizing job
opportunities, comparing a candidate profile with job descriptions,
preparing a basic tailored resume draft, and tracking application
progress.

> **Project status:** Academic/demo prototype. Job details are entered
> manually. The project does not connect to LinkedIn, Naukri, or other
> job portals, and it does not submit applications automatically.

## Table of Contents

-   [Overview](#overview)
-   [Problem Statement](#problem-statement)
-   [Objectives](#objectives)
-   [Key Features](#key-features)
-   [Technology Stack](#technology-stack)
-   [Project Architecture](#project-architecture)
-   [Folder Structure](#folder-structure)
-   [Application Workflow](#application-workflow)
-   [Database Design](#database-design)
-   [Backend Modules](#backend-modules)
-   [Installation and Setup](#installation-and-setup)
-   [Running the Application](#running-the-application)
-   [Testing the SQL Queries](#testing-the-sql-queries)
-   [Application Routes](#application-routes)
-   [Current Limitations](#current-limitations)
-   [Possible Future Enhancements](#possible-future-enhancements)

## Overview

JobPilot AI is a job application tracking prototype designed to keep
candidate information, job descriptions, resume drafts, and application
statuses organized in one place.

The application uses **Python with Flask** to handle web requests and
application logic. **SQLite** stores candidate profile information, job
listings, and application records. A separate Python module performs
basic keyword comparison between the candidate's profile and a job
description.

The codebase is separated into backend Python modules, SQL scripts, HTML
templates, CSS, and JavaScript so that each part can be reviewed and
demonstrated independently.

## Problem Statement

Job seekers may need to manage information from multiple job
opportunities, compare their existing skills with job requirements,
prepare role-specific resume drafts, and remember the status of each
application.

Keeping these details in separate documents or spreadsheets can make the
process difficult to organize. JobPilot AI provides a small centralized
application to manage these activities.

## Objectives

1.  Store candidate profile information in a database.
2.  Add and maintain job opportunities with their descriptions and
    links.
3.  Compare profile keywords with job-description keywords.
4.  Display matching and missing keywords as a basic guidance aid.
5.  Generate a text-based resume draft using information supplied by the
    candidate.
6.  Record resume review and approval.
7.  Track application statuses from saved to offer or rejection.

## Key Features

### 1. Candidate Profile Management

The candidate can enter and update: - Name and contact details -
Location and target roles - Skills - Education - Experience - Projects -
Professional summary - Existing resume text

The profile is stored in the `profile` table.

### 2. Job Management

The user can manually add a job with: - Company name - Job title -
Location - Source - Job URL - Full job description

The backend checks for a possible duplicate using company, title, and
location before inserting a new job.

The project includes three sample job records for demonstration. These
are **fictional demo listings**, not verified or active vacancies.

### 3. Profile-to-Job Keyword Matching

The backend: 1. Combines relevant text from the candidate profile. 2.
Extracts normalized keyword tokens from the profile and job
title/description. 3. Removes a small predefined set of common words. 4.
Finds the intersection of profile and job keywords. 5. Identifies job
keywords not found in the profile. 6. Calculates a simple overlap
percentage.

The displayed percentage is a **basic keyword overlap estimate**, not an
official ATS score and not a measure of actual hiring probability.

### 4. Resume Draft Generation

For a selected job, the application creates a text-based resume draft
from the candidate's saved profile fields and the detected matching
keywords.

The draft includes: - Candidate contact information - Target role -
Professional summary - Skills - Matching keywords already present in the
profile - Education - Experience - Projects - A reminder to verify the
content

The draft is saved in the application record and can be downloaded as a
`.txt` file.

The application does not invent qualifications or automatically add
missing skills as if the candidate possessed them. The candidate should
review and edit the draft before using it.

### 5. Resume Review and Application Tracking

The user can review a generated draft and record approval using the
confirmation control. After approval, the user can submit the
application manually on the employer's website and mark the record as
applied.

Application statuses supported by the current code: - `Saved` -
`Resume Ready` - `Approved` - `Applied` - `Interview` - `Rejected` -
`Offer`

## Technology Stack

  -----------------------------------------------------------------------
  Layer                   Technology              Purpose
  ----------------------- ----------------------- -----------------------
  Backend                 Python                  Application logic and
                                                  data processing

  Web framework           Flask                   Routes, requests,
                                                  responses, and page
                                                  rendering

  Database                SQLite                  Persistent storage

  Database language       SQL                     Table creation and data
                                                  queries

  Frontend structure      HTML / Jinja templates  Web page structure and
                                                  dynamic values

  Styling                 CSS                     Page layout and visual
                                                  styling

  Browser scripting       JavaScript              Live job-description
                                                  character counter

  Python database         `sqlite3`               Connects Python to
  interface                                       SQLite
  -----------------------------------------------------------------------

## Project Architecture

``` text
Browser
   |
   | HTTP request
   v
Flask routes (app.py)
   |
   +----------------------+
   |                      |
   v                      v
Database module       Business logic module
(database.py)         (backend_logic.py)
   |                      |
   v                      v
SQLite database       Keyword matching
(jobpilot.db)          Resume draft creation
   |
   v
Flask renders HTML templates
   |
   v
Browser displays the result
```

### Request flow

1.  A user opens a page or submits a form in the browser.
2.  Flask receives the request through a route in `app.py`.
3.  The route validates the submitted information and calls the required
    database or business-logic function.
4.  `database.py` connects to the SQLite database.
5.  `backend_logic.py` performs keyword matching or prepares a resume
    draft when required.
6.  Flask returns an HTML page, redirects to another page, or sends a
    downloadable text file.

## Folder Structure

``` text
JobPilot_AI/
│
├── app.py
├── database.py
├── backend_logic.py
├── requirements.txt
├── README.md
│
├── sql/
│   ├── schema.sql
│   └── queries.sql
│
├── templates/
│   ├── base.html
│   ├── home.html
│   ├── profile.html
│   ├── add_job.html
│   ├── job.html
│   ├── resume.html
│   └── error.html
│
├── static/
│   ├── style.css
│   └── script.js
│
└── generated/
```

### What each file does

  -----------------------------------------------------------------------
  File                                Responsibility
  ----------------------------------- -----------------------------------
  `app.py`                            Defines Flask routes, handles form
                                      submissions, coordinates database
                                      and business logic, and serves
                                      pages/downloads

  `database.py`                       Creates the SQLite connection,
                                      enables foreign keys, runs the
                                      schema, and inserts demo jobs when
                                      the jobs table is empty

  `backend_logic.py`                  Normalizes text, compares profile
                                      and job keywords, and builds the
                                      resume draft

  `requirements.txt`                  Lists the Python package
                                      dependencies

  `sql/schema.sql`                    Defines the `profile`, `jobs`, and
                                      `applications` tables

  `sql/queries.sql`                   Contains example SELECT, JOIN, and
                                      GROUP BY queries for database
                                      demonstration

  `templates/`                        Contains separate HTML/Jinja page
                                      templates

  `static/style.css`                  Contains the website styling

  `static/script.js`                  Updates the live character count
                                      for the job-description input

  `generated/`                        Stores text resume files created
                                      for download

  `jobpilot.db`                       SQLite database file created
                                      automatically when the application
                                      initializes
  -----------------------------------------------------------------------

## Application Workflow

### Step 1 -- Start the application

Run the Flask application. During startup, `init_db()` reads and
executes `sql/schema.sql`. The database and required tables are created
if they do not already exist.

### Step 2 -- Create or update the candidate profile

Open the Profile page and enter the candidate's details. The `/profile`
route updates the single profile record in SQLite.

### Step 3 -- Add a job

Open Add Job and enter the company, title, location, source, URL, and
job description. The `/jobs/add` route checks required fields and
possible duplicates before saving the job.

### Step 4 -- Compare the profile with the job

The dashboard and job detail page call the `matching()` function in
`backend_logic.py`. The application displays the keyword overlap
estimate, matching keywords, and missing keywords.

### Step 5 -- Generate a resume draft

Select the resume generation action for a job. The
`/jobs/<job_id>/generate` route calls `resume_draft()` and stores the
draft, score, and `Resume Ready` status in the `applications` table.

### Step 6 -- Review and download

Open the generated resume page, review the content, and download the
text file if required.

### Step 7 -- Approve and track

After reviewing the draft, confirm approval. The application records the
approval timestamp. The candidate then applies manually on the
employer's website and can mark the application as `Applied`. Other
statuses can be updated from the dashboard.

## Database Design

The SQLite database file is named `jobpilot.db`. It is created in the
project directory.

### Table: `profile`

Stores one candidate profile. The schema restricts the profile table to
the row with `id = 1`.

  Column          Description
  --------------- -------------------------
  `id`            Primary key; fixed to 1
  `name`          Candidate name
  `email`         Email address
  `phone`         Phone number
  `location`      Candidate location
  `roles`         Target roles
  `skills`        Candidate skills
  `education`     Education details
  `experience`    Experience details
  `projects`      Project details
  `summary`       Professional summary
  `resume_text`   Existing resume text

### Table: `jobs`

Stores manually entered job opportunities.

  Column          Description
  --------------- ----------------------------
  `id`            Auto-increment primary key
  `company`       Company name
  `title`         Job title
  `location`      Job location
  `source`        Where the job was found
  `url`           Job posting URL
  `description`   Job description
  `created`       Record creation timestamp

### Table: `applications`

Stores the tracking record associated with a job.

  Column          Description
  --------------- ----------------------------------------------------------
  `id`            Auto-increment primary key
  `job_id`        Unique foreign key referencing `jobs.id`
  `status`        Current application status
  `score`         Keyword overlap percentage calculated by the application
  `resume`        Generated resume draft text
  `approved_at`   Resume approval timestamp
  `applied_at`    Timestamp when the user marks the job as applied

The foreign key connects `applications.job_id` to `jobs.id`. The schema
enables cascading deletion of an application's record when its
referenced job is deleted.

## Backend Modules

### `database.py`

Main responsibilities: - Defines the SQLite database path. - Opens a
database connection using Python's built-in `sqlite3` module. - Sets
`sqlite3.Row` so query results can be accessed by column name. - Enables
foreign-key enforcement on each connection. - Reads and executes
`sql/schema.sql`. - Inserts the three demo jobs only when the jobs table
is empty.

### `backend_logic.py`

Main functions:

**`words(text)`** - Converts text to lowercase. - Extracts keyword-like
tokens using a regular expression. - Removes short tokens and predefined
stop words. - Returns a set of normalized words.

**`matching(profile_row, job_row)`** - Combines the profile's skills,
education, experience, projects, summary, and resume text. - Extracts
terms from the job title and description. - Finds matching and missing
terms. - Returns the overlap percentage, matching terms, and missing
terms.

**`resume_draft(profile_row, job_row, matched_keywords)`** - Builds a
text resume draft using the stored profile information. - Adds the
selected target job title and matching keywords. - Includes a reminder
to verify the draft before use.

### `app.py`

The main Flask application. It: - Initializes the Flask app. - Calls
`init_db()` during startup. - Defines routes for the dashboard, profile,
job creation, job details, resume generation, download, approval, and
status updates. - Calls database and business-logic functions. - Renders
the relevant HTML templates.

## Installation and Setup

### Prerequisites

-   Python 3.10 or later is recommended.
-   VS Code or another Python editor.
-   A web browser.
-   Optional: [DB Browser for SQLite](https://sqlitebrowser.org/) to
    inspect the database and execute the demonstration SQL queries.

### Windows -- PowerShell

Open PowerShell in the `JobPilot_AI` project directory.

**1. Create a virtual environment**

``` powershell
python -m venv venv
```

**2. Activate it**

``` powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\Activate.ps1
```

The terminal should display `(venv)` when activation succeeds.

**3. Install dependencies**

``` powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

**4. Start the application**

``` powershell
python app.py
```

### macOS / Linux

``` bash
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python app.py
```

## Running the Application

After Flask starts, open:

``` text
http://127.0.0.1:5000
```

The application runs locally on your computer. Keep the terminal open
while using it. To stop the development server, press `Ctrl + C` in the
terminal.

A simple health-check endpoint is also available:

``` text
http://127.0.0.1:5000/health
```

It returns a JSON response similar to:

``` json
{"status": "ok"}
```

## Testing the SQL Queries

1.  Run the application once using `python app.py`. This creates
    `jobpilot.db` and initializes the tables.
2.  Open DB Browser for SQLite.
3.  Choose **Open Database** and select the `jobpilot.db` file inside
    the `JobPilot_AI` project folder.
4.  Open the **Execute SQL** tab.
5.  Open `sql/queries.sql` in VS Code, copy a query, and paste it into
    the SQL editor.
6.  Click **Execute** to inspect the result.

The included SQL script demonstrates: - Viewing the candidate profile. -
Listing job records. - Joining applications with job details. - Counting
application records by status.

## Application Routes

  -----------------------------------------------------------------------------------------
  Route                                     Method                  Purpose
  ----------------------------------------- ----------------------- -----------------------
  `/`                                       GET                     Dashboard with jobs,
                                                                    matching information,
                                                                    and application counts

  `/profile`                                GET, POST               View and update
                                                                    candidate profile

  `/jobs/add`                               GET, POST               Display and process the
                                                                    add-job form

  `/jobs/<job_id>`                          GET                     View job details and
                                                                    keyword comparison

  `/jobs/<job_id>/save`                     POST                    Save a job to the
                                                                    tracker

  `/jobs/<job_id>/generate`                 POST                    Generate and store a
                                                                    resume draft

  `/jobs/<job_id>/resume`                   GET                     View a generated resume
                                                                    draft

  `/jobs/<job_id>/download`                 GET                     Download the draft as a
                                                                    text file

  `/jobs/<job_id>/approve`                  POST                    Record candidate
                                                                    approval

  `/jobs/<job_id>/mark-applied`             POST                    Mark an approved
                                                                    application as applied

  `/applications/<application_id>/status`   POST                    Update an application's
                                                                    status

  `/health`                                 GET                     Return application
                                                                    health status
  -----------------------------------------------------------------------------------------

## Current Limitations

-   Job listings are entered manually; there is no job-board API
    integration or job scraping.
-   The application does not automatically submit applications to
    employers.
-   Keyword matching is rule-based and uses simple word overlap. It is
    not an AI/LLM model, a semantic similarity system, or an official
    ATS scoring engine.
-   Missing keywords are suggestions to review against the candidate's
    actual experience. They should not be added as skills unless they
    are accurate.
-   Resume output is currently a plain text (`.txt`) file.
-   The project is a local academic/demo prototype. The Flask
    development server and fallback secret key are not configured for
    production deployment.
-   The included sample jobs are fictional demonstration data.

## Possible Future Enhancements

-   Add PDF and DOCX resume import and export.
-   Improve resume section parsing and formatting.
-   Add an optional language-model integration for assisted rewriting
    with candidate review.
-   Add charts and filters for application tracking.
-   Add authentication and secure multi-user profiles.
-   Integrate job sources through authorized APIs where available.
-   Add automated tests and production deployment configuration.

------------------------------------------------------------------------

## Author

**Project:** JobPilot AI -- Job Application Tracker\
**Type:** Academic / Portfolio Project\
**Primary technologies:** Python, Flask, SQLite, SQL, HTML, CSS,
JavaScript

For questions or suggestions, please open an issue in the GitHub
repository.

## License

No license has been specified yet. Add a `LICENSE` file if you intend to
publish the project with explicit reuse permissions.
