# User Guide Document

## System Overview

The Watchlist Tracker is a console-based application that helps users organize movies and TV shows they plan to watch.

Users can:
* Add movies or TV shows to a watchlist (FR1, FR2)
* View all saved watchlist items (FR3)
* Track and update watching progress (FR5, FR6)
* View current status of each item (FR4)
* Resume watching from last recorded progress (FR7, FR8)
* Remove items from the watchlist (FR9, FR10)
* Automatically save and load data between sessions (NFR2)

The program stores watchlist information locally so that users can continue tracking their progress each time they run the application.

## System Requirements

Before running the application, ensure the following are installed:
* .NET SDK version 10 or later
* A terminal or command-line interface (PowerShell, Bash, or VS Code Terminal)

## How to Run the Application:

1. Open a terminal

2. Navigate to the project folder CS690-FinalProject-2.0.0/WatchListProject/WatchList

3. Run the program:
   > dotnet run

The Watchlist Tracker menu will appear.

## Main Menu Options
When the program starts, the following menu options are displayed:
1. Add watch item (FR1, FR2)
   > Add a movie or TV show to the watchlist
2. View watch list (FR3, FR4, FR7, FR8)
   > Display all saved items, including status and progress.
3. Update progress (FR5, FR6)
   > Update last watched episode or mark item as completed.
4. Resume watching (FR7, FR8)
   > View saved progress and identify where to continue.
5. Remove item (FR9, FR10)
   > Delete an item and automatically update the watchlist.
6. Exit
   > Save data and close the program.

## Feature Descriptions
### Add Watch Item (FR1, FR2)
Allows users to add a movie or TV show to their watchlist.

User inputs:
* Title
* Type (Movie or TV Show)
The item is automatically saved after being added.

### View Watch List (FR3, FR4, FR7, FR8)

Displays all watchlist items with:
* Title
* Type (Movie or TV Show)
* Status (NotStarted, InProgress, Completed)
* Last recorded progress (e.g., Season/Episode)

This allows users to:
* See current progress (FR7)
* Quickly identify where to resume watching (FR8)

### Update Progress (FR5, FR6)
Allows users to update the progress of a selected item.

Options include:
* Update last watched episode (TV Shows)
* Mark item as Completed

Progress updates are automatically saved.

### Resume Watching (FR7, FR8)
Displays the saved progress for a selected watchlist item.
* Shows last recorded episode or progress
* Helps users easily determine where to continue watching

### Remove Watch Item (FR9, FR10)
Allows users to delete an item from the watchlist.
* A confirmation message appears before removal
* The watchlist is immediately updated after deletion

## Example Workflow

A typical user workflow:

1. Add a new TV show to the watchlist

2. Watch several episodes

3. Update progress using “Update progress” (FR5)

4. View watch list to see saved progress (FR7)

5. Use “Resume watching” to identify where to continue (FR8)

6. Mark the show as Completed (FR6)

7. Optionally remove the item from the list (FR9, FR10)

## Data Storage (NFR2)

All watchlist data is stored locally in:
> `watchlist.json`

* The file is automatically updated whenever changes are made
* Data is preserved between program runs
* Ensures reliable saving and retrieval of watchlist data


