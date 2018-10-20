## Version numbers explained

The scheme I use follows the pattern **1.2.3** and is more or less similar to semantic versioning.

In the above example, 1 is the **major** number, 2 is **minor** and 3 is **revision**. Major number is only increased for major new releases with major code and UI changes (not that often). Minor is increased for minor releases with a maximum of two or three feature additions and bugfixes. Revision is increased only for bugfix releases.

The version number is pulled from **AssemblyInfo.cs** (**AssemblyVersion** and **AssemblyFileVersion**). These two values can be changed either in project properties or manually in said file. Always change both.

For pre-release versions, the **PRERELEASE** constant boolean in **Program.cs** must be changed to **true**. This will display the string "Pre-release" after the version number in the About dialog (from version 1.0.3 onwards). Only minor and major releases need to use the pre-release identifier, revisions do not.