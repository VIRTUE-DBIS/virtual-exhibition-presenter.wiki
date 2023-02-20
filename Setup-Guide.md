# VIRTUE Setup guide

This guide explains step-by-step from zero to have the full VIRTUE
development environment set up.

## Terminology

VIRTUE is the collective name of [VREP](https://github.com/VIRTUE-DBIS/virtual-exhibition-presenter), the Virtual Reality Exhibition Presenter,
[VREM](https://github.com/VIRTUE-DBIS/virtual-exhibition-manager), Virtual Reality Exhibition Manager and [VREMui](https://github.com/VIRTUE-DBIS/virtual-exhibition-manager-ui.git), VREM's User Interface.
VRE-x usually stands for a Virtual Reality Exhibition and is suffixed by a name, e.g. vre-mixnhack19.

## Prerequisites:

- Grab yourself [JetBrains Toolbox](https://www.jetbrains.com/toolbox/app/) and install [IntelliJ IDEA](https://www.jetbrains.com/idea/) (used for VREM development) and [Rider](https://www.jetbrains.com/rider/) (used for VREP development)
- Install [Unity Hub](https://unity3d.com/get-unity/download) and install the newest version of [Unity3d 2020.3.X LTS]
- Install [MongoDB](https://docs.mongodb.com/manual/installation/) -- ideally using [Docker](https://www.docker.com/) -- and (optionally) [Robo3T](https://robomongo.org/download), a handy GUI for MongoDB.
- Clone [VREP](https://github.com/VIRTUE-DBIS/virtual-exhibition-presenter), [VREM](https://github.com/VIRTUE-DBIS/virtual-exhibition-manager) and, if needed [VREMui](https://github.com/VIRTUE-DBIS/virtual-exhibition-manager-ui.git), VREM's User Interface.
 in a way that they are siblings in the file tree.
 - Having a JDK is required for development hence, install [OpenJDK 11](https://jdk.java.net/java-se-ri/11)
 - **Important**: Having [Steam](https://store.steampowered.com/about/) and [SteamVR](https://store.steampowered.com/app/250820/SteamVR/) is essential, as well as having a HTC Vive Pro setup running. Please set those up accordingly beforehand.

## Setup

First, we'll set up VREM and import a VRE (we use for this setup a demo VRE, created at the 5th Open Cultural Data Hackathon, "Mix'n'Hack 2019". The VRE is called [vre-mixnhack19](https://github.com/VIRTUE-DBIS/vre-mixnhack19))

1. Navigate to your VREM clone
2. Build VREM by calling
```
./gradlew clean distZip
unzip build/distributions/virtual-exhibition-manager-$
```
3. Start MongoDB by calling (if you used Docker for MongoDB, as we recommend)
```
./launch_db.sh
```
Otherwise it's pretty easy to start an appropriate MongDB docker:
```
docker run --name vrem-container -d -p 27017:27017 mongo
```
If you have MongoDB installed without docker, just make sure you have MongoDB running on localhost and port `27017`.

4. Import the demo VRE (vre-mixnhack19) by calling
```
 virtual-exhibition-manager-$/bin/virtual-exhibition-manager import-folder --config=../vre-mixnhack19/mixnhack19.json --path=../vre-mixnhack19/exhibition --name=demo
```
5. Verify that the import was successful. Start Robo3T and connect to your database (host should be `localhost`, port `27017`). Navigating through the tree, you should see a database called _vrem_ with a collection called _exhibitions_ with a single object in it.
Make a note of the "_id" field of this collection.
If you chose not to install Robo3T, you can retrieve this collection ID simply by connecting to the database with the mongo shell:
```bash
$ docker exec -it <vrem-container docker container hash> /bin/sh
$ mongo
> use vrem
> db.exhibitions.find({}, {_id: 1})
```
6. **Optionally, only for VREM development** Start IntelliJ IDEA and open the `build.gradle` file in VREM folder to start developing on VREM.
7. **Optionally, only for VREMui development** Start JetBrains WebStorm (or similar) and open the VREMui folder. Run `npm install` there (WebStorm most likely prompts you to do so).

Now lets setup VREP (development):
1. Start UnityHub and click on the **ADD** button. Navigate to your VREP folder and add the VREP folder.
2. Select an appropriate Unity3D Editor for the project (should be 2018.4.X), open the project and wait (this might really take a while).
3. There is the **Project** tree in the bottom of the screen, navigate to `Scenes/Exhibition` and double click it, to open that scene.
4. Set Rider as your default IDE: In the Menu go to Preferences (**Edit/Preferences...**) and select **External Tools**, there chose Rider in the drop down at **External Script Editor**.
5. Double-click the `settings.json` file (the extension might be hidden) and wait a few seconds. Rider should open the settings file. Replace the existing entry in `exhibitionIds` with the one collected when you set up the exhibition in MongoDB above, adjust the VREM host if necessary and save the file.
6. Navigate to your VREM folder and start VREM with the following command (either create your config your copy the config from the `vre-x` folder into VREM:
```
virtual-exhibition-manager-$/bin/virtual-exhibition-manager server --config=mixnhack19.json
```
7. Navigate back to Unity and hit the play button
