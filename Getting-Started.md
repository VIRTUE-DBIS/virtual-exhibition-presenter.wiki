This is the general-purpose _Getting Started_ guide for Virtual Reality Exhibitions (VRE) as a user.
In other words: For someone who wants to create and explore a VRE.
The general-purpose _Getting Started_ guide for developpers will be available soon.

# Setup

## Prerequisites

The following steps have to be performed in any order.

**Front-end**

 * Get [Steam](https://store.steampowered.com/) and [SteamVR](https://store.steampowered.com/steamvr)
 * Have a HTC Vive (Pro) and set it up. There is an excellent [manual](https://support.steampowered.com/steamvr/HTC_Vive/) for this purpose.

**Backend**

 * Install and setup [MongoDB](https://docs.mongodb.com/manual/installation/). _(We highly encourage the usage of [Docker](https://www.docker.com/products/docker-engine), as the Backend, [VREM](https://github.com/dbisUnibas/virtual-exhibition-manager) supports a dockerized mongo instance very well)_
 * Get the backend, [VREM](https://github.com/dbisUnibas/virtual-exhibition-manager) and build it using [Gradle](http://gradle.org/):
```
git clone https://github.com/ppanopticon/virtual-exhibition-manager.git vrem
 cd vrem
 ./gradlew clean deploy
```

---

