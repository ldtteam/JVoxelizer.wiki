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

#### Step 2: Prepare your configurations- and jar-sections.
Since you do not want to make your users have to download the JVoxelizer jar from our repository, a good idea is to shade the jar into your mods jar.
Fortunately Minecraft Forge provides an easy way to do this, by copying the JVoxelizer jar into your jar when it is build.
This however needs to be configured and we need to tell Gradle what it should do with this jar.
So to start find or create the `configurations`-section in your `build.gradle`:
```gradle
configurations {
    //Configurations go here
}
```
Next add a new configuration called `shade` and tell gradle to not process dependencies of artifacts that we tell it to process with this configuration:
```gradle
configurations {
    shade {
        transitive = false;
    }
}
```
Now that we have a configurations with which we can detect dependencies that need to be shaded into your mods Jar, the next step is to tell gradle to copy these jars into your mods jar. Find the `jar`-section of your `build.gradle` and make sure it has a `from()`-section that copies the `shade`-jars into your jar, as well as a `manifest`-section that has the attributes: `ContainedDeps`, `Maven-Artifact` and `Timestamp` as shown below:
```gradle
jar {
    from (configurations.shade.files){
        include '*'
        into 'META-INF/libraries'
    }

    manifest {
        attributes([
                'ContainedDeps': configurations.shade.files.collect { it.name }.join(' '),
                'Maven-Artifact': "${project.group}:${project.archivesBaseName}:${project.version}:forge-1.12",
                'Timestamp': System.currentTimeMillis()
        ])
    }

    classifier 'universal-forge-1.12'
}
```
We also added a classifier to detect that the build jar is a `universal`, so for server and client, `forge`, so for Minecraft Forge, and `1.12`, for Minecraft version 1.12, jar.

#### Step 3: Add JVoxelizer to your dependencies.
First decide what kind of release type you want:
<a href="https://teamcity.ldtteam.com/viewType.html?buildTypeId=LetSDevTogether_JVoxelizer_Release_Release&guest=1">
<img src="https://img.shields.io/teamcity/http/teamcity.ldtteam.com/s/LetSDevTogether_JVoxelizer_Release_Release.svg?label=Release"/>
</a>
<a href="https://teamcity.ldtteam.com/viewType.html?buildTypeId=LetSDevTogether_JVoxelizer_Beta_Release&guest=1">
<img src="https://img.shields.io/teamcity/http/teamcity.ldtteam.com/s/LetSDevTogether_JVoxelizer_Beta_Release.svg?label=Beta"/>
</a>
<a href="https://teamcity.ldtteam.com/viewType.html?buildTypeId=LetSDevTogether_JVoxelizer_Alpha_Release&guest=1">
<img src="https://img.shields.io/teamcity/http/teamcity.ldtteam.com/s/LetSDevTogether_JVoxelizer_Alpha_Release.svg?label=Alpha"/>
</a>
Follow the link on one of the batches to find the available builds and jars. Write down the version number of one of the builds, this is also the version number of the JVoxelizer jar that you are going to use.

Next find your `dependencies`-section and add two entries:
```gradle
dependencies {
    shade (group: 'com.ldtteam', name: 'JVoxelizer', version: <your_jvox_version_goes_here>, classifier: 'forge-1.12')
    deobfCompile (group: 'com.ldtteam', name: 'JVoxelizer', version: <your_jvox_version_goes_here>, classifier: 'forge-1.12')
}
```

Now run `gradlew setupDecompWorkspace` from your project root and refresh your IDE.

#### Step 4: Preparing the mod.
Now that you have added JVoxelizer to your classpath, and java knows that it exists.
You will need to tell JVoxelizer to initialize it self.
Find your `@Mod`-class, and make it extend: `AbstractForgeMod`.
Find your event handler for: `FMLPreInitializationEvent`, and call `super.preInit(event);` as the first line of your event handler.
This loads up JVoxelizer and makes sure that everything is loaded when you need it.

#### Step 5: Party
Congratulations, you can now start porting your mod to JVoxelizer in a dynamic fashion. Simply replace the Minecraft classes with the JVoxelizer interfaces (remember that there are also Forge based implementations of these interfaces, which might possibly have the same name as a Minecraft class) and if you want to convert use the Forge based implementations and their static conversion methods.