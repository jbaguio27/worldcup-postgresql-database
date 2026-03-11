# World Cup⚽🏆PostgreSQL Analytics

A PostgreSQL project that models World Cup match data, loads data from a CSV file using Bash, and answers tournament questions with SQL queries.

## Project Overview

This project builds a small relational database for World Cup matches. It uses two normalized tables.

- `teams` for unique team names
- `games` for match results and score data

The project includes:

- a Bash script to import data from `games.csv`
- SQL queries to analyze tournament data
- a schema with primary keys and foreign keys

## Tech Stack

- PostgreSQL
- Bash
- SQL
- Git

## Database Schema

### teams

Stores each unique team once.

| Column | Type | Constraints |
|------|------|-------------|
| team_id | SERIAL | PRIMARY KEY |
| name | VARCHAR(50) | UNIQUE, NOT NULL |

### games

Stores each World Cup match.

| Column | Type | Constraints |
|------|------|-------------|
| game_id | SERIAL | PRIMARY KEY |
| year | INT | NOT NULL |
| round | VARCHAR(50) | NOT NULL |
| winner_id | INT | NOT NULL, FK to teams(team_id) |
| opponent_id | INT | NOT NULL, FK to teams(team_id) |
| winner_goals | INT | NOT NULL |
| opponent_goals | INT | NOT NULL |

## Relationship Logic

- One team can appear in many games
- Each game has one winner
- Each game has one opponent
- `winner_id` and `opponent_id` reference `teams.team_id`

## Project Structure

```

.
├── worldcup.sql
├── insert_data.sh
├── queries.sh
├── games.csv
└── README.md

````

## Setup Instructions

### Clone the repository

```bash
git clone https://github.com/your-username/worldcup-postgresql-analytics.git
cd worldcup-postgresql-analytics
````

### Create the databases

```bash
psql --username=freecodecamp --dbname=postgres -c "CREATE DATABASE worldcup;"
psql --username=postgres --dbname=postgres -c "CREATE DATABASE worldcuptest;"
```

### Load the schema

```bash
psql --username=freecodecamp --dbname=worldcup -f worldcup.sql
psql --username=postgres --dbname=worldcuptest -f worldcup.sql
```

### Make the import script executable

```bash
chmod +x insert_data.sh
```

### Insert the data

Main database:

```bash
./insert_data.sh
```

Test database:

```bash
./insert_data.sh test
```

## Data Import Script

The `insert_data.sh` script:

* clears existing rows
* resets identity values
* reads `games.csv`
* inserts unique teams into `teams`
* inserts match rows into `games`

## Example Queries

### Total goals from both teams in all games

```sql
SELECT SUM(winner_goals + opponent_goals)
FROM games;
```

### Most goals scored by one team in a single game

```sql
SELECT GREATEST(MAX(winner_goals), MAX(opponent_goals))
FROM games;
```

### Games where the winner scored more than two goals

```sql
SELECT COUNT(*)
FROM games
WHERE winner_goals > 2;
```

### Winner of the 2018 tournament

```sql
SELECT name
FROM games
JOIN teams ON games.winner_id = teams.team_id
WHERE year = 2018 AND round = 'Final';
```

### Teams in the 2014 Eighth-Final round

```sql
SELECT name
FROM teams
WHERE team_id IN (
  SELECT winner_id FROM games WHERE year = 2014 AND round = 'Eighth-Final'
  UNION
  SELECT opponent_id FROM games WHERE year = 2014 AND round = 'Eighth-Final'
)
ORDER BY name;
```

### Unique winning teams

```sql
SELECT DISTINCT t.name
FROM teams t
JOIN games g ON t.team_id = g.winner_id
ORDER BY t.name;
```

### Year and team name of champions

```sql
SELECT year, name
FROM games
JOIN teams ON games.winner_id = teams.team_id
WHERE round = 'Final'
ORDER BY year;
```

### Teams that start with Co

```sql
SELECT name
FROM teams
WHERE name LIKE 'Co%'
ORDER BY name;
```

## Dataset Summary

Using the FreeCodeCamp dataset:

* Total teams: 24
* Total games: 32
* Total goals: 126
* Highest goals in a single game by one team: 8

## Learning Goals

This project practices:

* relational database design
* normalization
* primary and foreign key relationships
* Bash scripting for ETL
* SQL joins, aggregations, filtering, and subqueries

## Possible Improvements

* add indexes for faster queries
* create reporting views
* containerize the project with Docker
* build a small analytics dashboard

## Author

Joseph Baguio
Aspiring Data Engineer from the Philippines building projects in SQL, Python, Azure, Databricks, and cloud data engineering.
