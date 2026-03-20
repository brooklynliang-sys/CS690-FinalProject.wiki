# Deployment Guide Document

## Overview

This document explains how to download, build, and run the Watchlist Tracker application.

The application is a console-based C# program built using .NET 10 and hosted in a GitHub repository.

Users can run the application locally and execute automated tests to verify that the system is working correctly.

Project repository: https://github.com/brooklynliang-sys/CS690-FinalProject

### Maintenance Phase Update:

The final version of the application includes all functional requirements (FR1–FR10) and has been refined for stability, usability, and correctness. Additional improvements ensure that watchlist updates, progress tracking, and data persistence behave consistently across all operations.

## Environment Requirements

Before running the application, ensure the following software is installed:

### .NET SDK

The application requires:

> .NET SDK 10

You can download it from the official Microsoft website.

To verify installation, run:

> dotnet --version

If the installation is successful, the installed version number will be displayed.

## Download the Application

Clone the project repository from GitHub.

> git clone https://github.com/brooklynliang-sys/CS690-FinalProject.git

Navigate to the project directory:

> cd CS690-FinalProject/WatchListProject/WatchList

Alternatively, users can download a specific release version from the GitHub Releases page:

https://github.com/brooklynliang-sys/CS690-FinalProject/releases

## Building the Application

Compile the project using the following command:

> dotnet build

This command will restore dependencies and build both the main application and the test project.

## Running Automated Tests

The project includes automated unit tests to verify the functionality of key modules and ensure that all functional requirements are correctly implemented.

These tests also support system reliability by confirming that operations such as adding, updating, and removing items behave consistently.

To run the tests, execute:

> dotnet test

This command will run all tests in the **WatchList.Tests** project.

Example output:

> Test summary: total: 10, failed: 0, succeeded: 10, skipped: 0,

All tests should pass before using the application.

## Running the Application

Navigate to the application folder and run:

> dotnet run 

The program will start and display the main menu:

> === Watchlist Tracker ===

> 1) Add watch item

> 2) View watch list

> 3) Update watching progress

> 4) Resume watching

> 5) Remove watch item

> 0) Exit

Users can select an option by entering the corresponding number.

## Project File Structure

The repository is organized as follows:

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

* WatchList contains the main application code.

* WatchList.Tests contains automated unit tests.

* WatchList.sln is the solution file used to manage the projects.

## Data Storage

Application data is stored locally in:

> watchlist.json

This file is automatically created and updated when users add or update watchlist items.

## Application Release

The application is released on GitHub using version tags.

Iteration releases:

> v1.0.0 — Iteration 1  
> v2.0.0 — Iteration 2  
> v3.0.0 — Maintenance / Final Release  

The final release (v3.0.0) includes full implementation of all functional requirements and represents the completed system.

