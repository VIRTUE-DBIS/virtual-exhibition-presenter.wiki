# Wall Model

The `wall` object represents a wall in a exhibition room.
Currently, rooms are of cuboid shape and thus each wall has an orientation.
In Unity's left hand coordinate system, NORTH is the direction along the z axis, EAST along the x axis and SOUTH and WEST along negative z and negative x, respectively.
This results in the player, looking towards the north wall (if correctly positioned).

## Properties

## Example

```
{
  "color": {
    "x": 0.7,
    "y": 0.7,
    "z": 0.7
  },
  "texture": "BRICKS",
  "direction": "WEST",
  "exhibits": []
}
```