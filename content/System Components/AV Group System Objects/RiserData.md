---
type: ComponentInDrawing
creation_date: 2024-03-13 16:10
factory: LISPSystem
composedOf:
aliases:
tags:
---
# RiserData

Stored in the vlax-ldata of the [[Modelspace]] of a [[AV-200 - Riser|riser]] drawing.


## Drawing~Handle
A way of referring to entities in a different drawing, simply the concatenation of the drawing's filename, with a delimiter, and the handle of the entity (or block definition)
`AV-100~6E1B` as an example, would be something with the handle `6E1B` from the drawing `AV-100`.dwg

## FloorplanFiles

^6ab4ea

"FLOORPLANFILES" 
The files to be used for [[MakeRiserFromFloorplans Command|MakeRiserFromFloorplans]] scans.
```LISP
("AV-100.dwg")
```
A simple list of drawing file names. Assumes (rightly so) that the drawings exist in the same directory. Should be replaced by functionality in [[Project Information Command]]

## FloorplanRooms
"FLOORPLANROOMS" 
The rooms found within the floorplan files
```LISP
(("AV-100~6E1B" 
  ("FLOOR" . "1ST FLOOR") 
  ("ROOMNAME" . "JOHN OLIVER AUDITORIUM") 
  ("ROOMNUMBER" . "1-C-201")
  ) 
 ("AV-100~A96F"
  ("FLOOR" . "3RD FLOOR") 
  ("ROOMNAME" . "EXECUTIVE BOARDROOM") 
  ("ROOMNUMBER" . "3C-245")
  )
  ...
)
```

^aab8c3

This is a library to look up a room. The key for each room is composed as follows:
"{{FloorplanDwg}}~{{RoomBlockDefinitionHandle}}"
Then there's a normal [[AssocObj]] style data structure that stores information about the room, to be used later.
>[!WARNING]
>If the room drawing file is renamed, all of its devices will be lost. These drawing name keys COULD be replaced with a new file name if needed.

## FloorplanRoom
Represents a room from a floorplan
```LISP
(Drawing~Handle
	("FLOOR" . FLOORNAME)
	("ROOMNAME" . ROOMNAME)
	("ROOMNUMBER" . ROOMNUMBER)
	)	
```


## FloorplanDevices
"FLOORPLANDEVICES" 
A list of devices scanned from floorplan files
```LISP
(("AV-100~14D8A" 
  ("DEVINFO" "ANT1" "#") 
  ("ROOM" . "AV-100~6E1B")
  ) 
 ("AV-100~14D4F" 
  ("DEVINFO" "ANT2" "#")
  ("ROOM" . "AV-100~6E1B")
  ) 
 ("AV-100~14D28" 
  ("DEVINFO" "ANT2" "#")
  ("ROOM" . "AV-100~6E1B")
  ) 
...
)
```

^db7649

This is a library to look up a device. The key for each device is composed as follows:
"{{FloorplanDwg}}~{{DeviceBlockHandle}}"
Then there's a nearly-normal **AssocObj**-style data structure that stores information about the device. This includes the deviceInfo, and the room Id.

## FloorplanDevice
Represents a device from a floorplan
```LISP
(Drawing~Handle
	("DEVINFO" TYPE ID)
	("ROOM" . Drawing~Handle (room))
	)
```
## DevicesByRoom
"DEVICESBYROOM" 
A list of devices organized by room
```LISP
(("AV-100~6E1B" 
  ("FLOOR") 
  ("WALL" ("AV-100~11EE1") ("AV-100~11EE1") ("AV-100~11F26") ("AV-100~11F26") ("AV-100~11F26") ("AV-100~11F26") ("AV-100~121B5") ("AV-100~121B5") ("AV-100~13BD8") ("AV-100~13BD8") ("AV-100~13C8C") ("AV-100~13C8C") ("AV-100~141C0") ("AV-100~141C0") ("AV-100~12A5B") ("AV-100~12A5B") ("AV-100~12A5B") ("AV-100~12A5B") ("AV-100~12A5B") ("AV-100~12A5B") ("AV-100~12A5B") ("AV-100~12A5B") ("AV-100~12A5B") ("AV-100~12A5B") ("AV-100~12A5B") ("AV-100~12A5B") ("AV-100~12A5B") ("AV-100~12A5B") ("AV-100~12A5B") ("AV-100~12224") ("AV-100~14B10") ("AV-100~14B4A") ("AV-100~143D7") ("AV-100~143D7") ("AV-100~14D28") ("AV-100~14D28")) 
  ("CEILING")
  ) 
("AV-100~A96F" 
  ("FLOOR" ("AV-100~A79B") ("AV-100~A7EE") ("AV-100~B296")) 
  ("WALL" ("AV-100~96CD") ("AV-100~96CD") ("AV-100~9E5A") ("AV-100~9FD3") ("AV-100~9FD3") ("AV-100~9FD3") ("AV-100~BBF7") ("AV-100~D5EA") ("AV-100~D5EA")) 
  ("CEILING" ("AV-100~A931") ("AV-100~9C28") ("AV-100~9C28") ("AV-100~B50C") ("AV-100~B50C") ("AV-100~B50C") ("AV-100~B50C") ("AV-100~B50C") ("AV-100~B50C") ("AV-100~B50C") ("AV-100~B50C") ("AV-100~B50C") ("AV-100~B50C") ("AV-100~B50C") ("AV-100~B50C") ("AV-100~A1AA") ("AV-100~AD88") ("AV-100~AACA") ("AV-100~AACA") ("AV-100~AB09"))) ("AV-100~BB53" ("FLOOR" ("AV-100~C4CE") ("AV-100~C3FF")) ("WALL" ("AV-100~C51F") ("AV-100~C51F") ("AV-100~C568") ("AV-100~C568")) ("CEILING" ("AV-100~C67F") ("AV-100~C67F") ("AV-100~C67F") ("AV-100~C67F") ("AV-100~C444") ("AV-100~C444") ("AV-100~C72D") ("AV-100~C483"))) ("AV-100~BB6A" ("FLOOR" ("AV-100~C169") ("AV-100~C118")) ("WALL" ("AV-100~BF65") ("AV-100~BF65") ("AV-100~C01C") ("AV-100~C01C")) ("CEILING" ("AV-100~C2EB") ("AV-100~C2EB") ("AV-100~C2EB") ("AV-100~C2EB") ("AV-100~BFE3") ("AV-100~BFE3") ("AV-100~C39A") ("AV-100~C094"))) ("AV-100~11E5F" ("FLOOR" ("AV-100~11E93")) ("WALL") ("CEILING")))
```

^988174

This is a library to look up devices to be found in a room. The key is the room's DwgHandle, which is followed by the riser-zones, and all of the floorplan device IDs found in that zone in that room. This seems to be important for when a device is moved, so that it may be re-moved to the correct new location.
## RoomsByFloor
"ROOMSBYFLOOR" 
The list of rooms organized by each floor
```LISP
(("1ST FLOOR" "AV-100~6E1B" "AV-100~11E5F") 
 ("3RD FLOOR" "AV-100~A96F" "AV-100~BB53" "AV-100~BB6A"))
```
Take each of the floor names from the rooms in FloorplanRooms, and then list the room floorplanIDs. This will simplify building the drawings later.

## RoomsByRiserDwg
"ROOMSBYRISERDWG"
The lists of rooms to be included on each riser drawing view
```LISP
(("AV-201" "AV-100~6E1B" "AV-100~11E5F") 
 ("AV-202" "AV-100~A96F" "AV-100~BB53" "AV-100~BB6A"))
```
This is the result of riser drawing organization. It is a list of all of the riser drawing names, and all of the floorplanIDs for the rooms found within those drawings.
## DeviceLevels
"DEVICELEVELS" 
The level at which each device should be inserted during device placement during riser drawing creation. This setting is currently assigned during **MakeRiserFromFloorplans** but it should be moved to [[DeviceManager Command|DeviceManager]]
```LISP
(("V1" . "Wall Display") 
 ("V2" . "Wall Display") 
 ("AV1" . "Wall Display") 
 ("FB1" . "Floor Box")
 ...
 )
```
List of all DeviceTypes from **DeviceManager**, along with a RiserLevel for each

## DeviceConnections
"DEVICECONNECTIONS"
Conduit connections as defined from [[ConduitFillAmazing Command|ConduitFillAmazing]], connecting devices' conduits to other devices.
```LISP
(("AV-100~96CD" nil) 
 ("AV-100~9706" nil) 
 ("AV-100~9C28" nil) 
 ("AV-100~9C4F" nil) 
 ...
 )
```
Each device FloorplanHandle Id, followed by a list that corresponds to that device's type's conduit definitions. If devices have been connected through **ConduitFillAmazing** the connection to the other device's FloorplanHandle is stored here.
