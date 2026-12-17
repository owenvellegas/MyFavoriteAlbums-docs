# Task Documentation for End Users

## Audience

This task document provides instructions for music fans who want to explore how to use the tabs to view statistics for the albums on the site. It covers the six tabs other than Home: Number One Albums, Top Albums by Year, Artists' Albums, Favorite Artists, Artist Comparison, and Vinyl. All steps can be performed from the main web interface: <https://cholstro.shinyapps.io/shiny-music/>

## How to View Number One Albums for Each Year

1. Select the **Number One Albums** tab.

   ![The Number One Albums tab selected](images/tab-number-one.png)

2. Drag each end of the slider to choose the range of years you would like to see each number one album from. You can also drag the blue bar between the two ends to keep the number of years the same and move both the start year and end year. A table showing the number-one album for each year in your range is automatically updated upon moving either slider to display the selected range.

   ![The year slider set from 2006 to 2012](images/number-one-slider.png)

   ![The table of number one albums for 2006 through 2012](images/number-one-table.png)

## How to See One Year's Albums

1. Select the **Top Albums by Year** tab.

   ![The Top Albums by Year tab selected](images/tab-top-albums.png)

2. Click the **Choose a year** menu and select a year. You can scroll the list or type a year to find it.

   ![The year menu open with 1996 highlighted](images/top-albums-menu.png)

3. Click **Submit**. A table lists that year's albums in ranked order, with the ranking, album, and artist.

   ![The ranked list of 1996 albums with the Submit button circled](images/top-albums-results.png)

> **Note:** The first time you use a tab with a **Submit** button, results appear only after you click **Submit**. After that, changing a menu updates the table right away.

## How to See One Artist's Albums

1. Select the **Artists' Albums** tab.

   ![The Artists' Albums tab selected](images/tab-artists-albums.png)

2. Click the **Choose a band or artist** menu. You can type part of a name to search the list. The menu shows the artists whose names contain your text, with your text highlighted. Select an artist.

   ![The artist menu showing results for the text "new"](images/artists-albums-search.png)

3. Click **Submit**. A table lists the artist's albums with the year and rating. Below it you see the number of albums and the artist's average rating.

   ![The albums table for Dave Matthews Band with the Submit button circled](images/artists-albums-results.png)

## How to Find the Artists With the Highest Average Ratings

1. Select the **Favorite Artists** tab.

   ![The Favorite Artists tab selected](images/tab-favorite-artists.png)

2. In the **Minimum number of albums** menu, choose how many albums an artist needs to appear. Leave **Exclude EPs and Live Albums** checked to leave those releases out, or clear the checkbox to include them.

   ![The minimum set to 8 with the exclude checkbox checked](images/favorite-artists-settings.png)

3. Click **Submit**. A table shows up to 15 artists, with the highest average rating first.

   ![The Favorite Artists table with the Submit button circled](images/favorite-artists-results.png)

## How to Compare Two Artists on a Chart

1. Select the **Artist Comparison** tab.

   ![The Artist Comparison tab selected](images/tab-artist-comparison.png)

2. Click the band name under **First band or artist** and **Second band or artist** to open the drop down menu and select an artist. You can type part of a name to search the list. The chart updates right away.

   ![The two artist menus set to Belle and Sebastian and Counting Crows](images/comparison-menus.png)

   An **Album Ratings** chart is displayed showing a colored line for each artist that connects the dots for each of their albums across the years.

   ![The Album Ratings chart with a line for each artist](images/comparison-chart.png ':class=wide')

3. Hover over a dot to see more details about that album. You see the year, rating, album, and artist for the dot.

## How to Find Highly Rated Albums Not Owned on Vinyl

1. Select the **Vinyl** tab.

   ![The Vinyl tab selected](images/tab-vinyl.png)

2. In the **Select which albums to display** menu, choose the lowest rating you want to see.

   ![The rating menu with four options](images/vinyl-menu.png)

3. Click **Submit**. A table lists the albums at or above that rating that the owner of the data does not have on vinyl.

   ![The Vinyl table for ratings of 9 and higher with the Submit button circled](images/vinyl-results.png)
