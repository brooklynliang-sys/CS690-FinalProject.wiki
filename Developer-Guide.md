# Developer Guide

## Overview

The Watchlist Tracker is a console-based application developed in C# using the .NET 10 platform.

The application allows users to manage a list of movies and TV shows, track their viewing progress, and resume watching content later.

The project was implemented in two iterations:

* Iteration 1 – basic working features and persistence

* Iteration 2 – improved architecture with modular design and automated testing

The goal of the project is to provide a simple tool for users like Chloe to keep track of their watchlist and viewing progress.

## Project Architecture

The application follows a modular architecture that separates responsibilities into different classes.

The main modules are:

> Program

> ConsoleUI

> WatchlistManager

> WatchlistStorage

> Models

Each module has a specific responsibility which improves readability, maintainability, and testability of the code.

## Main Components
### Program.cs

**Program.cs** is the entry point of the application.

Its responsibility is to initialize the core modules and start the user interface.

Example workflow:

> Program.cs

>    ↓

> ConsoleUI.Run()

>    ↓

> WatchlistManager

>    ↓

> WatchlistStorage

This design keeps the main program simple and delegates most logic to other classes.

## ConsoleUI

The ConsoleUI module handles all interactions with the user.

Responsibilities include:

* Displaying the main menu

* Receiving user input

* Calling the appropriate functions in the WatchlistManager

* Displaying results and messages

Example responsibilities:

* Add watch item

* View watch list

* Update progress

* Resume watching

* Remove watch item

Separating UI logic from business logic helps make the system easier to maintain and test.

## WatchlistManager

The WatchlistManager module handles the application's business logic.

Responsibilities include:

* Managing the watchlist data

* Adding new items

* Updating progress

* Removing items

* Retrieving watchlist information

The manager communicates with the storage module to persist data.

## WatchlistStorage

The WatchlistStorage module handles data persistence.

Responsibilities include:

* Loading watchlist data from file

* Saving watchlist data to file

Data is stored in a JSON file:

> watchlist.json

Using a separate storage module keeps file handling independent from application logic.

## Models

The Models file contains the data structures used by the application.

Examples include:

* WatchItem

* WatchItemType

* WatchStatus

These models define the structure of watchlist data used throughout the system.

## Project File Structure

The repository structure is organized as follows:

> CS690-FinalProject

> │

> ├ WatchList

> │  ├ Program.cs

> │  ├ ConsoleUI.cs

> │  ├ WatchlistManager.cs

> │  ├ WatchlistStorage.cs

> │  └ Models.cs

> │

> ├ WatchList.Tests

> │  ├ ConsoleUITests.cs

> │  ├ WatchlistManagerTests.cs

> │  └ WatchlistStorageTests.cs

> │

> └ WatchList.sln

This structure separates the main application code from the test project.

## Testing

Iteration 2 introduced automated unit testing using xUnit.

A separate project was created:

> WatchList.Tests

This project contains tests for the main modules.

### Modules Tested

* ConsoleUI

* WatchlistManager

* WatchlistStorage

Each test verifies that the module behaves as expected.

## Running Tests

Tests can be executed from the command line using:

> dotnet test

The command will automatically discover and run all tests in the test project.

All tests must pass before releasing the application.

## Data Persistence

Watchlist data is stored locally in a JSON file:

> watchlist.json

The file is automatically updated whenever the user:

* Adds an item

* Updates progress

* Removes an item

This ensures that data persists between application sessions.

## Known Limitations

The current version of the application has a few limitations:

* The user interface is console-based and does not include graphical elements.

* The watchlist data is stored locally and does not support cloud synchronization.

* Multi-user support is not implemented.

These limitations were acceptable for the scope of this course project.

Future Improvements

Possible improvements for future versions include:

* Graphical user interface (GUI)

* Cloud-based data storage

* Integration with streaming service APIs

* Search and filtering features for the watchlist

