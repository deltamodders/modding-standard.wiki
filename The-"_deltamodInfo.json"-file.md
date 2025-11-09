> [!IMPORTANT]
> If you do not know how to format a JSON, use the [MiscTools](https://deltamodders.github.io/misctools/)'s dedicated JSON page. The tool can generate JSONs for you.

# The `_deltamodInfo.json` file
Here is an example of a valid Deltamod info JSON:
```json
{
    "metadata": {
        "name": "example",
        "version": "1.0.0",
        "description": "Lorem ipsum",
        "author": ["Mod Developer 1", "Mod Developer 2"],
        "demoMod": true,
        "packageID": "website.mod.author",
        "url": "https://example.com",
        "tags": ["other", "customization"]
    },
    "deltaruneTargetVersion": "1.04",
    "neededFiles": [
        {
            "file": "data.win",
            "checksum": "YOUR CHECKSUM HERE"
        },
        {
            "file": "data2.win",
            "checksum": "YOUR SECOND FILE CHECKSUM HERE"
        }
    ]
}
```
This file contains:
- metadata that should be shown to the user (`metadata`);
- hashes to establish if your mod is compatible with the user's DELTARUNE installation (`neededFiles`);
- fields that are used by **DELTAHUB** to check for compatibility (`deltaruneTargetVersion`) or for their own UI (`metadata > url` and `metadata > tags`).

> [!IMPORTANT]
> Even if you do not want DELTAHUB to be compatible with your mod, **please fill in the DELTAHUB-specific fields.**<br /> To disable DELTAHUB 1-click for your mod, add an empty file to the root named `.disable_gb1click_deltahub`.

# `packageID` field
Starting with *Deltamod 1.2* a `packageID` can be added to mods. This is an unique identifier, similar to those of Android apps, used to identify the mod. Three blocks are required, and must be separated by a dot (.):
- block 1 (website);
- block 2 (author);
- block 3 (mod)

If you don't want to specify one of the fields, replace them with `und`.

> [!WARNING]
> You cannot use `und.und.und` as a package ID.

# `neededFiles`
In the neededFiles array, you can make sure your Deltarune files are the same ones as the ones on your user's computer.

For example, you can specify the SHA256 checksum to look for in the Chapter 4 data.win. You can use checksumming to check, for example, if your user has the same Deltarune version as you.

The format for a needed file is as follows and should be put in the array:
```json
{
     "file": "data.win",
     "checksum": "YOUR CHECKSUM HERE"
}
```
The `file` property should contain the relative path to a file and the `checksum` property should contain a SHA256 hash.