# User Guide Document

## System Overview

The Watchlist Tracker is a console-based application that helps users organize movies and TV shows they plan to watch.

Users can:
* Add movies or TV shows to a watchlist
* Track their watching progress
* Resume watching later
* Remove items from the list
* Automatically save their data between sessions

The program stores watchlist information locally so that users can continue tracking their progress each time they run the application.

## System Requirements

Before running the application, ensure the following are installed:
* .NET SDK version 10 or later
* A terminal or command-line interface (PowerShell, Bash, or VS Code Terminal)

## How to Run the Application:

1. Open a terminal

2. Navigate to the project folder CS690-FinalProject-2.0.0/WatchListProject/WatchList

3. Run the program using the command:
   > dotnet run

The Watchlist Tracker menu will appear

## Main Menu Options
When the program starts, the following menu options are displayed:
1. Add watch item
   > Add a movie or TV show to the watchlist
2. View watch list
   > Display all items currently saved in the watchlist.
3. Update progress
   > Update the last watched episode or mark a title as completed.
4. Resume watching
   > View the saved progress for a selected item.
5. Remove item
   > Delete a movie or TV show from the watchlist.
6. Exit
   > Save data and close the program.

## Feature Descriptions
### Add Watch Item
This option allows users to add a movie or TV show to their watchlist.

The user will be prompted to enter:
* Title
* Type (Movie or TVShow)
The item will be saved automatically after being added.

### View Watch List

Displays all watchlist items with the following information:
* Title
* Type (Movie or TVShow)
* Status (NotStarted, InProgress, Completed)
* Last watched episode

### Update Progress
Allows users to update the watching progress for a selected item.

Options include:
* Updating the last watched episode
* Marking the item as Completed

Progress updates are automatically saved.

### Resume Watching
This option displays the saved progress for a selected watchlist item.
If episode progress was recorded, the program will show which episode to resume from.

### Remove Watch Item
Allows users to delete an item from the watchlist.
A confirmation message will appear before the item is removed.

## Example Workflow

1. A typical user workflow might look like this:

2. Add a new TV show to the watchlist.

3. Watch several episodes.

4. Update the last watched episode using Update progress.

5. Later, choose Resume watching to see where to continue.

6. Once finished, mark the show as Completed.

## Data Storage

All watchlist data is stored in a local file:
> watchlist.json

This file is automatically updated whenever changes are made to the watchlist.

Because of this, the user's watchlist will still be available the next time the application is run.


