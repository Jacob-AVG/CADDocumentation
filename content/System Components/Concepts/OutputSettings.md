---
type: CADSystemConcept
---


# OutputSettings
Knowing where to store files is a problem.  AutoCAD has a tendency to just remember where you last published, for example, so when you change projects, and publish a package, you may end up putting the files in the incorrect location.

This is possibly made slightly more complicated due to all projects (ideally) having an identical folder structure.

In addition, it is possible, in our [[Structure of a Client or Location Folder|Client/Location folders]] to have multiple sub-projects inside of a parent client folder, all serviced by a single set of drawings.  In this case, especially, it can be complicated to know where to put files related to what project.

The OutputSettings command is meant to deal with this problem, by allowing you to select a current sub-project, and assign appropriate folders for various kinds of output.

OutputSettings *should* be run before almost ANY output function
