# VREP Wiki - Virtual Reality Exhibition Presenter Wiki

![An example of a virtual exhibition room with images at walls and a 3d object](http://make.opendata.ch/wiki/_media/project:globe.jpg?w=800&tok=325eb6)

This wiki contains guides and a data model documentation.

## Guides

See the [Manual](https://github.com/dbisUnibas/virtual-exhibition-presenter/wiki/Getting-Started) for a Getting Started guide for users and to learn how to setup an exhibition.

## Quick Start

### Prerequisites

 * ...
 * Steam, SteamVR and a HTC Vive Setup (like explained in the [manual](https://support.steampowered.com/steamvr/HTC_Vive/) )

### Setup

To setup VREP you are required to also have [VREM](https://github.com/dbisUnibas/virtual-exhibition-manager).
(_VREM Manual coming soon(tm)(tm))

 1. Download VREP from the releases page
 2. Prepare VREM(_TODO Add steps_)
 3. Extract all the downloaded files to location. Lets call this folder `vrep-folder`
 4. Optionally: Configure your setup by creating `settings.json` in `vrep-folder`. See the wiki page for the settings available.
 5. Start VREM
 6. Start VREP

### Usage

We use the term _virtual exhibition_ or _virtual world_ to describe the computer generated world you see. Your body will stay in the _physical world_ or _real world_.

In the virtual exhibition, you are basically free to move around (you actually move in the physical world).
However, note the cyan-ish grid which appears sometimes. This is an indication that you reached the borders of the physical world. To still move onwards, use your thumb on the controller pad. Press your thumb down to see the teleport target marker in the virtual world. Move the marker around by moving the controller. Once you release pad with your thumb, you will be teleported to that location within the virtual world.
To best use the teleport feature, always re-position yourself in the physical world center, so you have the maximal free space to explore.

To get to the next room, walk to a Teleport-Button and press the trigger (most probably your index finger), once the button is highlighted. You will the be teleported to the teleporter's destination.

## Manual - Developer

_Coming soon(tm)(tm)_