# PT_Deispeppinoified
### An version of [PT-Unofficialfix](https://github.com/Dockronic/PT-UnofficialFix) thats meant for modding purposes.. i think?
### This version of the decomp basically tries to minimize all instances of ``ispeppino`` if you couldnt guess already.
> [!NOTE]
> ### THIS DECOMP USES [PT-Unofficialfix](https://github.com/Dockronic/PT-UnofficialFix) AS A BASE WHICH IS A FORK OF [PT-Optimised](https://github.com/Dockronic/PT-Optimised) & [PT-EXtracted](https://github.com/setupwitch/Pizza-Tower-EXtracted)!

# Dependencies
- [Pizza Tower data file](https://store.steampowered.com/app/2231450/Pizza_Tower)
- [Pizza Tower Unofficial Fix Patch](https://gamebanana.com/tools/download/24401#FileInfo_1839669)
- [UndertaleModTool](https://github.com/UnderminersTeam/UndertaleModTool/releases/latest)
- [GameMaker LTS IDE Version 2022.0.1.31](https://gms.yoyogames.com/GameMaker-Installer-2022.0.1.31.exe)
- [GameMaker Runtime Version 2022.0.1.30](https://drive.google.com/file/d/1NGlNwAVUgff5biokP7SW8mbp4lYafb6e/view?usp=sharing)

(theres no steamworks sdk, i ate it)

# How To Install

<details>
  <summary><h2>IDE Setup</h2></summary>

  1. Install the [GameMaker LTS IDE Version 2022.0.1.31](https://gms.yoyogames.com/GameMaker-Installer-2022.0.1.31.exe).
  2. Attempt to install LTS runtime 2022.1.30.
     
  <details>
    <summary><h2>If the runtime failed to install</h2></summary>
  
  As of 6/9/2025, Runtime version 2022.0.1.30 is unable to download from yoyogames, this is why I have included a download link for it.
  
  ---
  
  1.  Install [GameMaker Runtime Version 2022.0.1.30](https://drive.google.com/file/d/1NGlNwAVUgff5biokP7SW8mbp4lYafb6e/view?usp=sharing).
  2.  Close **GameMaker LTS**.
  3.  Go to `C:\ProgramData\GameMakerStudio2-LTS\Cache\runtimes` and extract the runtime. (The extracted location must match this file path: `C:\ProgramData\GameMakerStudio2-LTS\Cache\runtimes\runtime-2022.0.1.30\receipt.json`)
      * **NOTE**: `ProgramData` is a hidden folder! Make sure to enable hidden files inside Windows Explorer!
  
  ---
  
  4.  Since a new runtime was downloaded, make sure to go into the `runtime.json` file in `C:\ProgramData\GameMakerStudio2-LTS`.
  
      It should look something like this:
  
      ```json
      {
        "active": "2022.0.3.99",
        "2022.0.3.99": "C:\\ProgramData/GameMakerStudio2-LTS/Cache/runtimes\\runtime-2022.0.3.99&https://gms.yoyogames.com/Zeus-Runtime-LTS.rss"
      }
      ```
  
      You want to make sure to change it to something like:
  
      ```json
      {
        "active": "2022.0.1.30",
        "2022.0.1.30": "C:\\ProgramData/GameMakerStudio2-LTS/Cache/runtimes\\runtime-2022.0.1.30&https://gms.yoyogames.com/Zeus-Runtime-LTS.rss",
        "2022.0.3.99": "C:\\ProgramData/GameMakerStudio2-LTS/Cache/runtimes\\runtime-2022.0.3.99&https://gms.yoyogames.com/Zeus-Runtime-LTS.rss"
      }
      ```
  
      Doing this *SHOULD* fix the issue of the runtime not installing. For me, I have had trial and error with it; sometimes I need to re-do the process over again after it doesn't work after one try.
  
  </details>
     
</details>

<details>
  <summary><h2>Project setup</h2></summary>

  Due to Pizza Tower costing money, I have created a script which should prevent anybody from compiling and playing this build without owning a copy themselves.

  (OPTIONAL) Disable `Real-time protection` in Windows Security, since this is going to copy a large amount of files it is heavily recommended.

  1. Download the 0.8.2.0 release build for [UndertaleModTool](https://github.com/UnderminersTeam/UndertaleModTool/releases/tag/0.8.2.0).

  2. Download [Unofficial Fix](https://gamebanana.com/tools/download/24401#FileInfo_1839669) and patch data.win file of Pizza Tower with data.xdelta file using [Deltapatcher](https://github.com/marco-calautti/DeltaPatcher).

  3. Open the data.win file of Pizza Tower.

  <img src=".github/Guide1.png">

  <img src=".github/Guide2.png">

  4. Press the `Run other script...` button.

  <img src=".github/Guide3.png">

  5. Run `SpriteRipper.csx`, this will rip the sprites from the data.win file and add them to the GameMaker project.

  <img src=".github/Guide4.png">

  6. Select the `PizzaTower_GM2` project folder.

  <img src=".github/Guide5.png">
  
  7. Edit or remove the .gitignore file from the repository, this will allow you to commit the assets in git.
</details>


## Credits for this version of the decomp
### theloser (me!) - for well making the modified decomp!

### Hg - for fixing Swap Mode stuff (and fixing other bugs) entirely!

# Find an issue?
### Please [report](https://github.com/theloser7455/PT_Deispeppinoified/issues/new/choose) it!
