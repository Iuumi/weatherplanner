# table of contents
## [about](#weatherplanner)
## [developer manual](#developer-manual)
#### - [overview](#overview)
#### - [installation](#installation)
#### - [running weatherplanner](#runnning-weatherplanner)
#### - [tests](#tests)
#### - [about api](#api)
#### - [known bugs & roadmap](#known-bugs)

# weatherplanner

[weatherplanner](https://weatherplanner-d3mi.vercel.app/) is an application used intended for displaying the weather for multiple locations for specified periods of time!

weatherplanner can be used for...
- planning hikes: weather in your area and at your trail
- planning travel trips: weather in your area and a different country

## target browsers

weatherplanner is designed for desktop viewing on chrome, firefox, edge, and safari. the website has not been designed with mobile in mind. 

---

# developer manual

## overview
#### front end: 
'public/': html, css, javascript
libraries used: leaflet & chart.js

#### back end:
'index.js': node.js and express
database: supabase is used to save stored plans
external api: open-meteo (forecasts), called through the server
hosting: vercel

## installation
**pre-requisites**: a [supabase account](https://supabase.com/) and a [vercel account](https://vercel.com/) 

1. clone the repository: 'git clone https://github.com/Iuumi/weatherplanner.git'

2. create your .env file in your project root with the following:
```
   SUPABASE_URL= (insert here)
   SUPABASE_KEY= (insert here)
```

3. create your table in supabase:

```
create table if not exists plans (
  id bigint generated always as identity primary key,
  plan_name text not null,
  locations jsonb not null,
  start_date date not null,
  end_date date not null,
  created_at timestamptz default now()
);
```
- make sure policies allow reading, inserting, and deleting

4. connect your supabase and vercel to your github repo


## running weatherplanner
- you can run the application locally through something like live server, but supabase will not work since it isn't connected, so do not use that to test saved plans

- pushing to your github will cause vercel to redeploy, which would allow you to view live changes there

## api tests

api tests were done with insomnia
- get: 'https://weatherplanner-d3mi.vercel.app/api/plans'
- get: 'https://weatherplanner-d3mi.vercel.app/api/weather?city=Baltimore'
- post: 'https://weatherplanner-d3mi.vercel.app/api/plans'
body should be set to 'json' with the following in it:
```
{
  "planName": "Hiking trip",
  "location": "College Park",
  "start": "2026-12-16",
  "end": "2026-12-20"
}
```

## api

#### `GET /api/weather?city=<name>`
looks up the city's coordinates and returns the daily forecast in fahrenheit.
 
- **Query parameters:** `city` (required)
- **Success (200):**
  ```json
  {
    "city": "Baltimore",
    "state": "Maryland",
    "daily": {
      "time": ["2026-12-16"],
      "temperature_2m_max": [48.7],
      "temperature_2m_min": [45.1],
      "precipitation_probability_max": [34]
    }
  }
  ```
- **Errors:** `400` missing city, `404` city not found, `500` weather service failure

#### `GET /api/plans`
returns all saved plans from the database.
- **success (200):** JSON array of plans
- **errors:** `500` database error
 
#### `POST /api/plans`
saves a new plan to the database.
- **body (JSON):** `[planName, locations, startDate, endDate]`
- **success (200):** the saved row(s)
- **errors:** `400` invalid input, `500` database error



## known bugs
- rain chance will be null for far off dates
- plans are added into one database currently, so right now this site is not ready to be released to the public
#### roadmap: adding accounts, being able to edit a plan, adding more than one location
