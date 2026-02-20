This is for someone maintaining the code.

Example structure:

## Developer Documentation – Iteration 1
### Architecture Overview

The system is a console-based C# application using .NET.

### Main Components

* Program.cs – User interface and control logic

* WatchItem – Domain model

* WatchlistStorage – JSON persistence

* Enums for Type and Status

### Data Persistence

* Uses System.Text.Json

* File: watchlist.json

* Auto-load on startup

* Auto-save on modification

### Known Limitations

* All logic in Program.cs

* No unit tests yet

* No database