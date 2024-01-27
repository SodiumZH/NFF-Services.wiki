If you get a crash before seeing the game window ("launching crash" below), try:
1) Delete the `/META-INF/jarjar` folder inside BMFramework .jar pack.
2) If it doesn't fix, get a new (unmodified) BMFramework .jar file, locate the conflicting mod, then:
3) Delete the .jar related to "mixinextras" in the conflicting mod's `/META-INF/jarjar`. If it doesn't have one but has other packed-in .jars, extract these jars and find out if there's "mixinextras" in the same path, and delete it if existing. 
4) If (3) doesn't work, replace the conflicting mod's "mixinextras" packed-in jar with the "mixinextras" jar taken from BMFramework jar file, then rename the jar into the original mixinextra jar filename in the conflicting mod. For example, if BMFramework has a `mixinextras-0.2.1.jar` inside, and the conflicting mod has a `mixinextras-0.2.0.jar`, then delete the 0.2.0 jar in the conflicting mod, put the 0.2.1 jar inside, and rename it to 0.2.0. 

**Note: jar files can be packed and unpacked like .zip files. To pack things into .jar, simply pack them into a zip and manually change the extension name to jar.**

If the methods still doesn't fix it, please report issues and upload debug.log, latest.log and if possible, launcher logs.