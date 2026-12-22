# SQLAB 🧪

**SQL + LAB: a self-checking SQL lab that runs entirely in the browser.** [Open the live lab](https://ilaygal.github.io/sql-review-room/)

A practice lab for Data Analyst students (interface in Hebrew). Students write real SQL against a music-charts database (songs and artists) and the page checks each answer on the spot.

## What's inside

- **Six guided lessons**, from the basics to joining tables: selecting columns, sorting and TOP, filtering, pattern search with LIKE, aggregation with GROUP BY, and JOINs between two tables.
- **Short "learn" cards** with worked examples, plus animations for the harder ideas (such as how a JOIN matches rows).
- **Automatic checking**: every answer runs against the database and is compared with the expected result, with hints when it's not right yet.
- **Playground** for free queries on the same data, with the table diagram (ERD) at hand.
- **Guided tour** of the page for first-time users. Progress is saved in the browser.

The data is simulated: real song and artist names, generated numbers for practice.

## How it is built

A single HTML file, no build step and no server. SQL runs in the browser with SQLite compiled to WebAssembly (sql.js).

Built through AI-assisted development (Claude Code).
