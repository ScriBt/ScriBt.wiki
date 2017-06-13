## Lets talk "Code"

ROM.sh is the main file, containing all the logical/programmatical stuff to run various modules inside ScriBt

Files in src/ are **Not Code** - but are Informational Modules, which are required by ScriBt to execute any module

## `src` - Directory Structure  

| File/Folder      | Information                                                              |
| ---------------- | -------------------------------------------------------------------------|
| upScriBt.sh      | A script which updates **ScriBt** to the latest version |
|                  | Provides changelog from **local tag** to the **latest tag** |  
|                  | Inspired from JustArchi's updater-code for the [ArchiKitchen Project](https://github.com/JustArchi/ArchiKitchen) |
|                  | Initially developed by me, completely re-written later by [Tim Schumacher](https://github.com/TimSchumi) |
| ---------------- | ---------------------------------------------------------------------------
dist_db.rc       | Script to detect a distro and assign a package list according to its **Version** as well as its **Year Of Release**  
----------------------------------------------------
color_my_life.rc | Script to provide colors to ScriBt  
----------------------------------------------------
distro/*.rc      | Folder containing `*.rc` files for each Supported distro, named after the ID of each distro. Contains Package-List assignments according to its **Year of Release**  

pkgs/D_XY_.rc - Folder containing `*.rc` files which contain Package Lists according to the **Year of Release**  
              - X/Y denotes the Last two digits of **Release Year**  
              - Required for Ubuntu/Debian based GNU/Linux distributions

roms/caf/[ROM_NAME].rc - Consists of Information on a ROM's Source in GitHub (or any code-hosting website)
                       - ROM present in here should be buildable for CAF (Qualcomm) devices, as well as for Pixel/Nexus Devices
                       - Information required by a ROM
                          - ROM's GitHub Organization/User name (eg. LineageOS)
                          - Name of ROM's manifest repo (eg. android.git)
                          - ROM's codename (lineage)
                       - If the ROM source contains both CAF as well as Non-CAF (Pure AOSP) sources, AND if their
                         CAF branches contain the word 'caf' in it (DirtyUnicorns/NitrogenOS for instance), then
                         a variable 'CNS' is required to be set to 'y' in this way
                         `CNS="y";`

