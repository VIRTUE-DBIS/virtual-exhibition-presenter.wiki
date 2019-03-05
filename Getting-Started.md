This is the general-purpose _Getting Started_ guide for Virtual Reality Exhibitions (VRE) as a user.
In other words: For someone who wants to create and explore a VRE.
The general-purpose _Getting Started_ guide for developpers will be available soon.

# Setup

## Prerequisites

The following steps have to be performed in any order.

**Front-end**

 * Get [Steam](https://store.steampowered.com/) and [SteamVR](https://store.steampowered.com/steamvr)
 * Have a HTC Vive (Pro) and set it up. There is an excellent [manual](https://support.steampowered.com/steamvr/HTC_Vive/) for this purpose.
 * Get the [the lates VREP release](https://github.com/dbisUnibas/virtual-exhibition-presenter/releases)

**Backend**

 * Install and setup [MongoDB](https://docs.mongodb.com/manual/installation/). _(We highly encourage the usage of [Docker](https://www.docker.com/products/docker-engine), as the Backend, [VREM](https://github.com/dbisUnibas/virtual-exhibition-manager) supports a dockerized mongo instance very well)_
 * Get the backend, [VREM](https://github.com/dbisUnibas/virtual-exhibition-manager) and build it using [Gradle](http://gradle.org/):
```
git clone https://github.com/dbisUnibas/virtual-exhibition-manager.git vrem
 cd vrem
 ./gradlew clean deploy
```
 * To use the [default configuration](https://github.com/dbisUnibas/virtual-exhibition-manager/blob/master/config.json) for the backend, you will have to manually create a database named `vrem` with a collection named `exhibitions` (note the plural). This step is only required the very first time you setup VREM. We suggest to use we suggest to use [Robo 3T](https://robomongo.org/download) for this step.

---

Once the prerequisites are fulfilled, one can start creating an exhibition.

## Creating an Exhibition via JSON definition

Before you start it is helpful to organise the exhibition's images in a file tree (a folder hierarchy).
Create a folder for each room you want to have, within those room folders, create four folders for each of the walls: NORTH, EAST, WEST and SOUTH. Add the corresponding images to the 'wall' folders. This helps keeping things organised.

Then create an empty text file right next to your images folder and call it `exhibition.json`.
See the [exhibition reference](https://github.com/dbisUnibas/virtual-exhibition-presenter/wiki/Exhibition) for details.

## Adding the exhibition to the backend

To connect to the [MongoDB](https://docs.mongodb.com/manual/installation/) instance, we suggest to use [Robo 3T](https://robomongo.org/download). Using robo, one can easily insert a JSON representation of an exhibition.
