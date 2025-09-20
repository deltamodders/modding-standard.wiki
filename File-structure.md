# Structure
The Deltamod standard has its own structure for modpack archives.<br />
# Archive types
The supported archive formats are **``.zip``, ``.7z``, ``.tar.gz`` and ``.lzma``**. However, for broader compatibility with other websites, we suggest you use ZIP.
# Archive contents
When reading a modpack, Deltamod needs the following files to properly parse the mod. They must be added at the *root of the archive*!
* ``_deltamodInfo.json``, a metadata file containing metadata and compatibility info about the mod.
* ``modding.xml``, an XML file containing patch nodes (instructions on how and what file to patch).

Other files that are not necessary but are recommended to add are:

* ``_icon.png``, an icon that Deltamod will display to the user. It must be in *1:1* resolution (a square) or otherwise it will be squished.
* A ``screenshots`` folder containing screenshots numbered from 1 to 2 and in PNG format (so 1.png, 2.png, etc...). **Recommended for DELTAHUB compatibility.**

After these, you are free to add other files to be referenced by the XML file in order to patch Deltarune (such as XDelta patches or external file overrides).