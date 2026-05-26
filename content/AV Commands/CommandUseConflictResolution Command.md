---
type: AutoCADCommand
commandName: CommandUseConflictResolution
blurb: 
aliases: [CommandUseConflictResolution]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Admin]
dwgtypes: 
  - "[[Any Drawing]]"
---
# CommandUseConflictResolution



The stats files collected by the command use analysis tool will occasionally become conflicted,
due to dropbox issues.
[[CommandUseConflictResolution Command|CommandUseConflictResolution]] attempts to read all command use stats files,
along with the conflicted copies, and merge the data within, to reduce the files down to a single file.
