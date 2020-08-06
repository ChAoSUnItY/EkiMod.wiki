**Contents**
- [Summary](#Summary)  
   - [JsonFormat](#JsonFormat)  
- [Establishment](#Establishment)  
- [Benefits](#Benefits)  

`This page is not talking about Block#Anchor.`

## Summary
Station system provides player a brand new experience of making a realistic railway system. It is store at world's save file (`./[world name]/eki-stations/[station name with postition].json`). In current version's json format, it has:  
* Name (Yes, it's station's name)  
* Pos (Position of the block)  
* Lines (Lines that pass through this station) _(Optional)_  
* Operator (Company or people that maintain this station) _(Optional)_  
These elements will use in these gadgets or blocks so you'll get a more clear list of "stations". See Establishment.
### JsonFormat  
Files can be edited except when your server is running, also, files don't save when the game crashed or the
```json
{
    "name": "Forest Valley Station",
    "x": -280,
    "y": 68,
    "z": 99,
    "lines": [
        "Purpur Line"
    ],
    "operator": "Highland Railway"
}
```
## Establishment  
<img align="right" width="400" height="400" src="https://user-images.githubusercontent.com/43753315/89524052-74e0ef80-d816-11ea-8ed5-9dd1abf7aac6.PNG">
To create a valid station, you'll need to place an anchor block for your station. Once placed, right-click the anchor, it'll open a GUI like the picture on the left. There are two parts in it, the description part and customize part. In customize part, once you done typing your station name in the text field, click "Confirmed" button, and it'll create a station. 
 
## Benefits  
Once your station is valid and online to work, your ticket vendor's station list (on the left side of GUI) will add the station you added (See `Block#Ticket Vendor`), you can click it and it'll automatically calculate the distance from the vendor (or the anchor vendor registered/bound to) you are interacting with to the anchor a.k.a. the station. Simple and useful.  

And yes, **it is a good option to manage your server by using this system.**