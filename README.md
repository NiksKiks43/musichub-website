# MusicHub — Music Store Web App

A web version of my **MusicHub Database System** (originally built in MS Access with a SQL Server script). It turns the 10-table relational database into a working music store website with orders, reports and a live SQL lab.

> Database project by Angela Nicole O. Martinez. Sample data for demonstration; artist names are used as sample data only.

## Features

- **Browse:** search tracks, filter by genre or artist, and see album, genre, duration and price
- **Play (demo):** playing a track adds a row to `ListeningHistory`
- **Artists:** artist cards with country, debut year, albums and track count
- **Orders:** build an order, set the customer, date and payment method, and place it. It saves one `OrderHeader` row and one `OrderLine` row per track, like the Access form and subform. Each order has a printable receipt.
- **Reports:** Sales Summary, Most Played Tracks, Average Price by Genre, Revenue by Payment Method, and the Track List Report
- **SQL Lab:** 12 saved queries (JOIN, WHERE, GROUP BY, SUM, COUNT, AVG, HAVING), plus a free editor that runs real SQL on SQLite in the browser using [sql.js](https://github.com/sql-js/sql.js)

New orders and plays are saved in your browser (`localStorage`). Click **Reset demo data** in the footer to clear them.

## Database (10 tables, 3NF)

`Artist`, `Album`, `Genre`, `Track`, `Customer`, `OrderHeader`, `OrderLine`, `Playlist`, `PlaylistTrack`, `ListeningHistory`

## Tech used

- HTML, CSS and JavaScript (one file: `index.html`)
- SQLite in the browser with sql.js, which loads from cdnjs
- MS Access and SQL Server for the original database

## How to run

Open `index.html` in a browser. The SQL Lab needs an internet connection to load the SQL engine. Without one, the saved queries still show their results, but the free editor won't run.

To publish it, go to **Settings → Pages** in this repository, choose **Deploy from a branch**, then pick `main` and `/ (root)`.
