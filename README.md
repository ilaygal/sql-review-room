# SQL Review Room

**Self-checking SQL practice that runs entirely in the browser.** [Open the live page](https://ilaygal.github.io/sql-review-room/)

A review page for Data Analyst students (interface in Hebrew). Students write real SQL against a preloaded music-charts database and get instant feedback.

## Features

- **Five guided lessons** plus a mixed review: selecting columns, sorting and TOP, filtering, pattern search, aggregation and GROUP BY.
- **Short "learn" cards** with worked examples before each exercise set.
- **Automatic checking**: each answer is run and compared with the expected result.
- **Playground** for writing free queries on the same data.

## How it is built

A single HTML file. SQL runs in the browser with SQLite compiled to WebAssembly (sql.js), so there is no server and nothing to install.

Built through AI-assisted development (Claude Code).
