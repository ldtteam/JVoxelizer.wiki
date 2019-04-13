This guide will help you through porting your mod in a dynamic fashion to JVoxelizer.
This will be the easiest kind of port for most developers, as it will load the Minecraft version specific jar as a library dependency into your mod and with small changes to its mod class you will be good to go.

_This guide will be focused on Minecraft Forge, for Minecraft version 1.12._
_If you use a different Mod-Loader or a different Minecraft version, please change the version entries, as well as the shading logic in accordance with your Mod-Loader and Minecraft version._

#### Step 1: Adding the LDTTeam Maven repository.
To access the jars that our build system creates for you, you will need to add the LDTTeam Maven repository to your `build.gradle` before you can proceed.
Adding the repository is fairly simply. Find your `repositories`-section in your `build.gradle` and add the repository.
If your `build.gradle` does not have such a section, create one.
Then add the entry for the LDTTeam Maven repository:
```gradle
    maven {
        name 'LDTTeam - Modding'
        url 'https://ldtteam.jfrog.io/ldtteam/modding/'
    }
```
In the end your `build.gradle` repository section will look something like this:
```gradle
repositories {
    //Other repositories go here, if you have them
    maven {
        name 'LDTTeam - Modding'
        url 'https://ldtteam.jfrog.io/ldtteam/modding/'
    }
}
```

#### Step 2: Prepare your configurations section.
Since you do not want to make your users have to download the JVoxelizer jar from our repository, a good idea is to shade the jar into your mods jar.
Fortunately Minecraft Forge provides an easy way to do this, by copying the JVoxelizer jar into your jar when it is build.
This however needs to be configured and we need to tell Gradle what it should do with this jar.
So to start find or create the `configurations`-section in your `build.gradle`:
```gradle
configurations {
    //Configurations go here
}
```