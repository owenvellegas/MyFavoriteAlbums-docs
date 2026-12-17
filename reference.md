# Reference Documentation

## FAQs

### App Users

**What is the difference between ranking and rating?**
Ranking refers to an album's position on a list comparing albums from the same year. A ranking of 1 is the best album for that year. Rating refers to a score out of 10 given by the data owner. A rating of 10 is the best.

**What does "not owned on vinyl" mean?**
This refers to the creator of the album data. If an album is "not owned on vinyl," the creator of the album data does not own the album as vinyl in real life. The Vinyl tab lists these albums for the ratings you choose.

**How does the Favorite Artists tab decide how many artists to show?**
The Favorite Artists tab shows up to 15 artists. Artists can only show if they have at least the selected number of albums recorded in the data. If there are more than 15 artists with the number of albums recorded, the tab will show the 15 with the highest average album rating. If there are less than 15, the tab will show all of them. The tab excludes EPs and live albums from showing if the checkbox is checked. The checkbox is checked by default.

### Developers

**Do I need to know Shiny to use or change the data in the app?**
No. You need only basic R to run the app with your own data. The process is to install the packages, replace the CSV file, and click Run App. You would only need to use Shiny to change a tab's layout or inputs.

**Does the app need a database or an API?**
No. The app reads one CSV file, `data/album-rankings.csv`, when it starts and keeps it in memory as a data frame.

**Does the order of columns or rows matter for uploading my own album data?**
No. Only the headings need to match their column. The code finds each column by its heading, and each tab sorts the rows itself.

## Data Reference

Your CSV file must be named `album-rankings.csv` and be in the `data` folder. Type the column headings in the first row exactly as shown, including capitalization.

| Column | What to enter | Example |
|---|---|---|
| `Year` | The year of the list, as a four-digit number | `2019` |
| `Ranking` | The album's position on that year's list. 1 is best. | `1` |
| `Album` | The album title | `August and Everything After` |
| `Artist` | The artist name, spelled the same way every time | `Counting Crows` |
| `Rating` | A number out of 10. 10 is best. | `10` |
| `Vinyl` | `v` if the album is owned on vinyl. Leave blank if not. | `v` |
| `EP` | `EP` if the album is an EP. Leave blank if not. | `EP` |
| `Live` | `Live` if the album is a live recording. Leave blank if not. | `Live` |

Enter at least one `EP` and one `Live` value somewhere in the file. If either column is completely blank, the Favorite Artists tab shows nothing.

## Tab Reference

The app has seven tabs. Each tab's calculations are in its own R file. The layout of the tabs is in `app_ui.R`, and `app_server.R` connects each tab's inputs to its results.

| Tab | What you choose | R file |
|---|---|---|
| Home | Nothing | `home.R` |
| Number One Albums | A range of years | `number_one_albums.R` |
| Top Albums by Year | A year | `albums_by_year.R` |
| Artists' Albums | An artist | `albums_by_band.R` |
| Favorite Artists | A minimum number of albums, and whether to exclude EPs and live albums | `fav_bands.R` |
| Artist Comparison | Two artists | `compare_bands.R` |
| Vinyl | A minimum rating | `vinyl.R` |

The Top Albums by Year, Artists' Albums, Favorite Artists, and Vinyl tabs have a **Submit** button. Click it the first time to show results. After that, changing a menu or checkbox updates the results right away.

## Glossary

| Term | Definition |
|---|---|
| CSV | Comma-separated values. A plain text file where each line is a row and commas separate the columns. |
| EP | Extended Play. A shorter release than an album of a few songs. |
| Live Album | An album with songs recorded live from a concert. |
| Flag | A column where a provided value marks the heading a yes. A blank means no. |
| Ranking | An album's position on one year's list, where 1 is best. Albums are only compared to others created in the same year. |
| Rating | A score out of 10 provided by the album data's owner, where 10 is the best. Used to compare albums based on liking. |
| Shiny | An R package. Made for interactive web apps to build tabs, menus, and tables. |
| Vinyl | A physical record. The Vinyl column marks that the album data's owner has a physical vinyl copy of the album. |
