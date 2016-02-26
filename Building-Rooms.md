# Building Rooms

## Folder structure for rooms:

```
World
  -- Region Name
    -- Area Name
```

## Room Structure:
The parent object is the name of the area, in the example below it's called prison.
Each object inside prison starts from 0 and has to be an int. You can have as many objects inside the prison as you like
these make up the rooms in the area.

```
exports.prison {
    0: {
        clean: false,
        modified: "",
        title: "A hallway Room",
        description: "You are in a dark hallway",
        terrain: "city",
        exits: {
            South: {
                name: "South",
                location: {
                    region: 'valston',
                    area: 'prison',
                    areaID: 0
                },
                locked: false,
                hidden: false
            }
        },
        players: [],
        mobs:[],
        items: [],
        defaults: {
            mobs: [],
            items:[]
        }
    }
```
## Room Properties

## Clean

This is set to false when a player takes an item or attacks a mob in a room, this property is used to check if to update the room or not.

## Modified 

This is linked to the above, the modified property will contain a timestamp, this will also be checked in the update function. This is to help reduce the amount of rooms that are looped through in the update function.

Title and description should be obvious, so I'll skip to terrain.

### Terrain 
Terrain will be used to determine what sound an object will make. 

For example if you get disarmed. Your sword will clang on a cobbled street if your in a city. If your in the wilderness it will be more of a thud.

### Exits

Currently exits are only north, east, south, west, up and down. The structure is as follows:

```
 South: {
     name: "South",
     location: {
         region: 'valston',
         area: 'prison',
         areaID: 0
     },
     locked: false,
     hidden: false
 }
```

Object starts with the name of the exit, the name property is what is shown to the player in the room exit list.
The location property is where that exit will take you. 
Exits can be locked, hidden, open these are all boolean values.

### Players

Players get added to the player array when they enter a room, they are also removed when they leave

### Mobs

This is the mobile array, that mobs get added too (more info to come)

### Items

This is the items array, that items get added too (more info to come)

### Defaults

This object contains two arrays, items and mobs it's here that you will add your room items and mobs. When the room update function is called it will look in the default object and populate the room items and mobs array.


