#What do the colors mean ?

![Colors](https://cloud.githubusercontent.com/assets/14874906/20798870/6f6693e0-b806-11e6-81cc-9bde431a4e5a.png)

[!] in..

    RED - The Particular Task has Failed / User has Entered an Incorrect Value

    BLUE - Information

    GREEN - Task Completed

    YELLOW - Task to be under Execution

    PINK - AutoBot speaks

[?] in..

    RED - A Question is asked

[>] in..

    CYAN - An Answer is Expected :P

[#] in..

    PINK - Root Access Prompt

This method of coloring is **Relevant_Coloring** and is inspired from [a scene in Person of Interest](https://goo.gl/photos/s8YpQL1eBxSYwCWS7) and ADB Logs on a phone (Log types like E for Error, F for Fatal etc.)

#Automation Notes

Users can add their own commands in the default sequence ( I do it )

For Automating ScriBt

1. Create a config file of any name, in .rc format (eg. aosp_huashan.rc)

Enter this code in that file

`AUTOMATOR="true_dat";`

This makes itself detectable by ScriBt  
Now, fill the Information with reference to this File  

https://gist.github.com/a7r3/9fdbf9cca66c339cc87858960149ac09

Everything you think would be used by ScriBt should be filled.

**There's an example file to make things simple**

https://gist.github.com/a7r3/3a25437701b844e302b36333c054feb3  

2. Enter this on Terminal to Start with Automation

```
bash ROM.sh automate
```

ScriBt would display the available automation config files, select the one you want to execute, It'd do it for you  

#####Functions that can be automated

* sync
* pre_build **^**
* build
* the_cherries

**^** - The Device Tree must be Compatible with the ROM you're building (Extra Toolchain Configs, Overlays etc. **ROMNIS-fying is taken care of in Point 3b** ) Else, Issues :) :P

#Variables necessary for Automation

Since Vars have been removed from PREF.rc, those info will be seperately provided by me in the snippet below...

https://gist.github.com/a7r3/9fdbf9cca66c339cc87858960149ac09

#Transferability

```bash ROM.sh cd <directory>```

1st Parameter - Indicates that you want to transfer it - alias is 'cd' to make it similiar with the 'cd' command

2nd Parameter - The directory to which you need to transfer ScriBt

Make sure you enter a proper directory, which has **read/write permissions**. This action will **transfer** ScriBt to the directory mentioned by the user as well as **execute** it from that directory.

If you want to automate the ScriBt after changing directory, then 3rd Parameter should be 'automate'. It'd look like this...

```bash ROM.sh cd <directory> automate```

# Updates

ScriBt is updated on the basis of the Version Number mentioned in a file named VERSION

**Do not try to EDIT it**

If the Version Number in GitHub is more than the Local Version number, then ScriBt will prompt the user to update.
If there are modifications present in the old version, then ScriBt moves it to a folder named 'old'. You will find your old Scripts there.

```upScriBt``` does the Updating work.

**ROM.sh** first checks for a newer version of upScriBt.sh and **downloads it** if available.
**upScriBt.sh then checks updates** for the other files on the basis of the above Procedure

# Automated Cherry-Picking

The title says everything. In Automated Mode, this function picks the commits which are mentioned in the Config.
Information needed by this function are...

`URL` -> Link of the GitHub repo in which you want to pick a commit.

URL should be in the format `https://github.com/[user_org]/[repo_name]/tree/[branch_name]`  
To get this format, open the repository, and choose the branch you want, It'd reload with the specified format, use it.

**Example** : https://github.com/a7r3/ScriBt/tree/master

`DIR` -> Directory under which the commit has to be picked

`CID` -> The SHA ID of the commit. It should be either Forty or Seven Character String

In a config file, to cherrypick a commit, enter these lines

```
DIR="foo";
URL="bar";
CID="lol";
cherrypick "$DIR" "$URL" "$CID"
```