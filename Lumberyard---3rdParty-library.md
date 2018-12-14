Adding a custom 3rdParty library to Lumberyard

## Defining a Global Library
You need to create a json file defining the library that you want to add.

```
{
    "name": "zlib",
    "source": "@3P:zlib@",
    "description": "ZLib Library",
    ...
}
```

This is the basic information provided to ,
* name: is the libraries name used to include it in Lumberyard projects using uselib, note when including it with uselib the name needs to be all caps, so for the example above you would use `"uselib"=["ZLIB"]`.
* source: location of the library, `@3P:` defines the lumberyard/3rdParty directory.
* description: brief description of the library.

the other major items you will need to define are

* includes: listing of all includes the library needs, this can be relative to "source" directory or full paths
* defines: Pre-processor defines add to the compile
* lib_required:

This json file will need to be place into the lumberyard/dev/\_WAF\_/3rdParty directory. Once you have added the file the Lumberyard setup will have to be altered to force the waf system to include the library in the build.

Locate the file lumberyard/dev/SetupAssistantConfig.json and add an entry for your library

```
{
    "identifier" : "zlib",
    "name" : "zlibName",
    "version": "various",
    "source" : "zlib/1.2.8-pkg.2",
    "optional" : 0,
    "description" : "zlibDescriptionSummary",
    "detailedInstructions" : "zlibDetailedInstructions",
    "roles" : ["compilegame", "compilesandbox", "setuplinux"],
    "symlinks" :
    [
        {
            "source" : "zlib/1.2.8-pkg.2",
            "destination" : "$CODEFOLDERNAME$/SDKs/zlib-common",
            "exampleFile" : "zlib.h"
        }
    ]
}
```

* identifier: is the name use in the {library}.json file
* name:
* source: identifies the projects directory relative to the lumberyard/3rdParty directory
* optional:
* description:
* detailedInstructions:
* roles: list the roles used in the setup assistant to identify when the library will be used

After the project has been added you will need to delete a cache file to force waf to update all the settings and build a library definition for the new lib. Delete the lumberyard/dev/BinTemp/3rdParty.json file are re-run `lmbr_waf configure`.
This will re-create 3rdParty.json file with the new library ready to use for any project in Lumberyard.

## Defining a Gem Library
see [Adding Third-Party Libraries](https://docs.aws.amazon.com/lumberyard/latest/userguide/waf-adding-third-party-libraries.html)

## Using the Lib in a Gem



