A **level** is a set of **tiles** arranged in a [square grid](https://en.wikipedia.org/wiki/Square_tiling).

Each tile appears as a 32x32px composite image on the grid. It is rendered by drawing 3 **layers** on top of each other, each layer being represented by 1 PNG image.

The "ground" layer is drawn first. Then comes the "prop" layer. And the "character" layer is on top (drawn last).

"Ground" and "prop" layers are made of **physical bodies** defined in *bodies.json*.

"Character" layer is made of **character templates** defined in *mobs.json*. Despite its name, mobs.json contains mobs AND heroes.

One can use the **Body Editor** to create and update physical bodies. A **Character Editor** might also be created in the future but doesn't exist yet.

A physical body contains the following properties:

| Property | Purpose |
| ------------- | ----- |
| uniqueId      | technical field used to identify the image in the tileset. This is defined by the Body Editor and is read-only. Don't try to change it |
| tileset | technical field used to identify the image in the tileset |
| tilesetReference      | technical field used to identify the image in the tileset |
| tilesetCoord | technical field used to identify the image in the tileset |
| layer | set to "ground" or "prop", depending on the body layer |
| allowFlying | defines if flying characters can cross this body. This property is also used by the "field of vision" algorithm to check if the vision may cross the body or if it's blocked |
| allowTerrestrial | defines if terrestrial characters can cross this body. Right now, characters don't have a property to set their type so they're all considered terrestrial |
| allowAquatic | defines if aquatic characters can cross this body |
| allowUnderground | defines if underground characters can cross this body |
| allowEthereal | defines if ethereal characters can cross this body. Ethereal characters should be able to cross most bodies, including brick walls |
| behavior | this is a javascript object intended to store a set of events that might be fired when the player interacts with this body. The events should launch callback methods that will implement the intended logic |
