# Task Documentation for Developers

## Audience

This task document provides instructions for developers who want to run MyFavoriteAlbums on their own and analyze their own list of albums. It covers setting up dependencies involving R, running the app, and adding your own CSV file of album data. You should have read the [conceptual overview for developers](conceptual-developers.md) to understand how the app works and have basic R and programming experience.

## Prerequisites

- A spreadsheet program (Microsoft Excel or Google Sheets) to create your CSV file

## How to Set Up R and Install Packages

Follow these steps if you do not have R, RStudio, and the packages shiny, dplyr, ggplot2, and plotly already installed.

1. Download and install R from [cran.r-project.org](https://cran.r-project.org) for your operating system.
2. Download and install RStudio Desktop from [posit.co/downloads](https://posit.co/downloads).
3. Open RStudio. The IDE opens with a text cursor next to a `>` symbol prompting for input.
4. Type `install.packages(c("shiny", "dplyr", "ggplot2", "plotly"))` and press enter. RStudio prints installation messages and the `>` cursor should reappear.
5. Type `library(shiny)` and press enter. If no error message appears, the packages are installed.

## How to Run the App

Follow these steps to get a copy of the program to run on your computer.

1. Go to [github.com/UW-Example-Student/MyFavoriteAlbums](https://github.com/UW-Example-Student/MyFavoriteAlbums), select **Code**, and select **Download ZIP**.

   ![The Code menu on GitHub with Download ZIP circled](images/github-download-zip.png)

2. Unzip the file if your browser did not do it for you. Your folder should contain `app.R`, a `data` folder, and several other files.
3. In RStudio, select the open file button, and open `app.R` from the unzipped folder. The `app.R` code appears in the editor.

   ![The RStudio open file button circled](images/rstudio-open-file.png)

4. At the top right of the editor click **Run App**. The app opens and shows the Home tab, with a welcome message and totals for the sample albums and artists.

   ![The Run App button circled in the RStudio editor](images/rstudio-run-app.png)

5. To end running the app, close the window the app opened in.

## How to Create Your CSV Data

Follow these steps to create your own CSV file of album data.

1. Open Microsoft Excel or Google Sheets and create a new spreadsheet.
2. Type these column names in the first row with exact spelling and capitalization. This is important for the app to be able to use each column of the CSV file.

   ![The first row of a spreadsheet with the column names Year, Ranking, Album, Artist, Rating, Vinyl, EP, and Live](images/csv-headings.png)

3. Enter data for each album as a row below this header row using this format:
   1. **Year:** the year of the album as a four digit number, for example 2019
   2. **Ranking:** the position of that album ranked out of every album input from that year
   3. **Album:** the album name
   4. **Artist:** the artist name
   5. **Rating:** a number out of 10
   6. **Vinyl:** type `v` if you own the album on vinyl and leave blank if not
   7. **EP:** type `EP` if the album is an EP and leave blank if not
   8. **Live:** type `Live` if the album is a live recording and leave blank if not
4. Enter at least one `EP` and one `Live` album somewhere in the list. If either column is completely blank, the Favorite Artists tab shows nothing.
5. Save the data as a CSV file named `album-rankings.csv`. To do this in Excel, click **File > Save As** and choose **CSV (Comma delimited)**. To do this in Google Sheets, click **File > Download > Comma-separated values**.

## How to Replace the Sample Data With Your Data

Follow these steps to have the app run using your created CSV file.

1. In any file manager or command line interface, open the `data` folder within the unzipped project folder.
2. Rename the existing CSV file from `album-rankings.csv` to `album-rankings-sample.csv`. This step keeps the sample data within the folder but avoids it being referenced.
3. Copy your created file `album-rankings.csv` into the `data` folder. There should be both `album-rankings-sample.csv` and `album-rankings.csv`. The app reads your file `album-rankings.csv`.
4. In RStudio, click the **Run App** button to run the app.
5. Check the Home tab. The album total is one lower than the number of album rows you entered. This is expected.
