Welcome to the CS690-FinalProject wiki!

***

## Assigned Scenario
A Day in the Life of Chloe  

### Morning  

Chloe scrolls through her streaming app while sipping her coffee. She’s been meaning to start a new series but can’t remember which one her friend recommended last week. Was it that sci-fi show? Or maybe the murder mystery?  

She flips through the app’s suggestions, feeling a little overwhelmed. There’s a list of “Watch Later” titles somewhere, but it’s buried deep in the interface, cluttered with random movies she saved months ago.  

### Late Morning  

At work, Chloe chats with a colleague about their weekend plans. “I’m finally catching up on that historical drama you mentioned,” they say. Chloe nods enthusiastically, but inside she’s thinking, “Wait, I was supposed to watch that too!”  

She jots the title down in her notes app but forgets about it as the day goes on.  

### Lunch  

During lunch, Chloe overhears another conversation about a must-watch movie. She scribbles the title on a sticky note and sticks it in her bag.  

She starts thinking about her growing pile of sticky notes, random lists, and mental reminders about movies and shows she wants to watch. “I really need to organize this,” she mutters.  

### Afternoon  

Chloe gets a text from her friend Sam: “Did you finish the thriller series yet? Let’s talk about it tonight!”  

Chloe panics. She remembers starting the show but can’t recall which episode she left off on. A quick search through the streaming app doesn’t help much, and she ends up skipping ahead accidentally, spoiling part of the plot.  

### Evening  

Back home, Chloe scrolls through her streaming app again. The cluttered interface, endless recommendations, and lack of organization make her want to give up. She stares at the sticky notes piling up on her desk, thinking, “There has to be a better way to keep track of what I’m watching.”

***

## Business Requirement
The system shall help users organize and track movies and TV shows they want to watch by storing watch lists and viewing progress in a simple and accessible way.

***
## Use Cases (UC)
* UC1: Add Watch Item
  * [FR1: The system shall allow the user to add a movie or TV show to a watch list](https://github.com/brooklynliang-sys/CS690-FinalProject/issues/4#issue-3898518966)
  * [FR2: The system shall store the title and type (movie or TV show)](https://github.com/brooklynliang-sys/CS690-FinalProject/issues/5#issue-3898521034)
* UC2: View Watch List
  * [FR3: The system shall display all saved watch items](https://github.com/brooklynliang-sys/CS690-FinalProject/issues/6#issue-3898521964)
  * [FR4: The system shall show the status of each item (not started, in progress, completed)](https://github.com/brooklynliang-sys/CS690-FinalProject/issues/7#issue-3898523102)
* UC3: Update Watching Progress
  * [FR5: The system shall allow the user to update the last watched episode](https://github.com/brooklynliang-sys/CS690-FinalProject/issues/8#issue-3898524284)
  * [FR6: The system shall allow the user to mark an item as completed](https://github.com/brooklynliang-sys/CS690-FinalProject/issues/9#issue-3898525071)
* UC4: Resume Watching
  * [FR7: The system shall display the last recorded progress for a selected item](https://github.com/brooklynliang-sys/CS690-FinalProject/issues/10#issue-3898525520)
  * [FR8: The system shall allow the user to quickly identify where to resume watching](https://github.com/brooklynliang-sys/CS690-FinalProject/issues/11#issue-3898526042)
* UC5: Remove Watch Item
  * [FR9: The system shall allow the user to remove a watch item](https://github.com/brooklynliang-sys/CS690-FinalProject/issues/12#issue-3898526443)
  * [FR10: The system shall update the watch list after removal](https://github.com/brooklynliang-sys/CS690-FinalProject/issues/13#issue-3898526913)
***

## Non-Functional Requirements
* NFR1 – [Usability: The system shall be easy to use through a simple console-based interface.](https://github.com/brooklynliang-sys/CS690-FinalProject/issues/2#issue-3898388131) It is appropriate because Chloe needs a quick and distraction-free way to track shows without clutter.
* NFR2 – [Reliability: The system shall consistently save and retrieve watch list data without loss.](https://github.com/brooklynliang-sys/CS690-FinalProject/issues/3#issue-3898395723) It is appropriate because The system shall consistently save and retrieve watch list data without loss.

***

## Constraints
* The user interface shall be console-based
* The system shall be developed using dotnet version 10

***

## Prioritization
### User Cases
* High: Add Watch Item, Update Watching Progress  
* Medium: View Watch List, Resume Watching  
* Low: Remove Watch Item

### Functional Requirement Prioritization
* High: FR1–FR6 (core tracking functionality)
* Medium: FR7–FR8 (resuming viewing)
* Low: FR9–FR10 (list maintenance)

Reason: Tracking and updating progress is critical before viewing or managing the list.

***

## Prototype
[Prototype page](https://github.com/brooklynliang-sys/CS690-FinalProject/wiki/Prototype)