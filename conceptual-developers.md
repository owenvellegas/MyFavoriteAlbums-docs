# Conceptual Overview for Developers

## What My Favorite Albums Is

My Favorite Albums is a web app programmed in R using the Shiny framework. The app loads a personal data collection of albums and their ratings from a CSV file. The app turns it into an interface to explore lists or charts of the albums from different years based on filtering and sorting criteria.

This overview is for developers to understand the main components of the app and how it works. It is written to help you with getting started with running the app locally, loading your own data, and reading the code or making changes to it. You should be comfortable with installing the software and have a little experience with R. For step-by-step instructions, see the [task documentation for developers](tasks-developers.md).

## What the App Can Do

On the site you can explore seven tabs. The file that supports each tab is in parentheses:

- A home tab displaying a welcome and all data totals for albums and artists (`home.R`)
- The number one album from each year (`number_one_albums.R`)
- The full list of albums per year (`albums_by_year.R`)
- Every album by one artist and their average ratings (`albums_by_band.R`)
- The artists with the highest average ratings (`fav_bands.R`)
- The comparison of two artists' ratings on a chart (`compare_bands.R`)
- Top-rated albums the owner doesn't have on vinyl (`vinyl.R`)

If you replace the data with your own CSV file, you can filter and analyze your own album selection with the tab options. The current functionality on the app interface is read-only and doesn't support any further actions such as adding/deleting albums, making an account, external ratings, or sharing/saving data.

## Environment and Technologies

The app is written in R and runs in RStudio. It uses an R package called Shiny for interactive web apps.

The app loads four packages:

- **shiny:** The web app framework for the page layout, tabs, buttons, menus, and rerunning code on user input.
- **dplyr:** Handles filtering, sorting, and selecting from the data.
- **ggplot2:** Drawing the line chart for the artist comparison.
- **plotly:** Making the chart interactive for hovering your mouse to see the album.

These packages allow the app to not use any database or server and run on [shinyapps.io](http://shinyapps.io/) (hosting service).

## App Structure

The app has four parts: an entry point file to run the app, the UI defining the seven tabs, the server logic for handling user input to output, and a small file per tab that contains the function for the respective filtering. Every tab reads an R data frame (table) loaded from the CSV. The per-tab files are listed in [What the App Can Do](conceptual-developers?id=what-the-app-can-do).

## The Data

The CSV file contains one row per album per year. The current sample contains 945 albums from 1993 to 2025. Each row records the year the album was released, the album's ranking for that year, the title, the artist, and a rating out of 10. There are three additional columns for flagging if the album is owned on vinyl, is an EP, or is a live recording album. For the exact columns, see the [data reference](reference?id=data-reference).
