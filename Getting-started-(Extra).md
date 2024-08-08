This guide will help you do the initial setup for building the Extra patch.
It's assumed you're running Windows. It's possible to fully build the patch on other OSes but it's not covered by this guide.

# Prerequisites

Required tools:

- JDK
  - Any modern version should work, to avoid issues just install
    [Temurin 11 x64](https://adoptium.net/temurin/releases/?version=11&os=windows&arch=x64&package=jdk).
- IntelliJ IDEA
  - Free community version is fine.
- Homebrew PSP SDK
  - The patch was build with Minimalist PSPSDK 0.11.2r3
    - [Download](https://sourceforge.net/projects/minpspw/files/SDK%20%2B%20devpak/pspsdk%200.11.2/)
      from SourceForge, [mirror](https://mega.nz/file/DZs3mbgK#H6bGiR6GIR2BZ5nuCWuY-UQRm49ocuh3CnRI3-I8I50).
    - The installer should have SHA256 hash `93B08FABA72D47C6F91AC72E8361D05F96257D2456EB402096EF7BC32193D662`.
    - Don't change default install location.
  - Modern PSP SDK will probably work too.
- PPSSPP

Required files:

- Extracted retail Extra Japanese ISO.
- Extracted retail Extra English ISO.
- **Decrypted** EBOOT.BIN file from the English ISO (located `PSP_GAME/SYSDIR/EBOOT.BIN`).
- `fine.exe` from the English patcher (located `res/patch/fine.exe`).
  - You can also build it from [sources](https://github.com/ccc-tl/fine/tree/fate).
- Downloaded GitHub repositories:
  - [translation-tools](https://github.com/ccc-tl/translation-tools)
  - [toolkit-template](https://github.com/ccc-tl/toolkit-template/)

# Environment variables setup

You need to set up few environment variables:

- `FE_PROJECT_BASE` - empty directory you created somewhere for all the project files.
- `PSPSDK_HOME` - should be `C:\pspsdk`.
- `PPSSPP_HOME` - should be PPSSPP installation directory.

Restart Windows Explorer (or just restart your PC) after setting them to avoid issues.

# Building tools source code

Open `translation-tools/build.gradle` in IntelliJ IDEA.
Wait for the project to fully load and download dependencies.
Try to build it with `Build -> Build Project`, if it doesn't work fix the issue before continuing.

# Preparing source files

Create `%FE_PROJECT_BASE%/Fate/TMP` directory and inside it add:

- `ULUS10576.BIN` which is the decrypted `EBOOT.BIN` file.
- Create `us` directory and add there `PSP_GAME` and `UMD_DATA.BIN` which are the directory and file you get from extracting the English ISO.
- Create `jp` directory and add there `PSP_GAME` and `UMD_DATA.BIN` which are the directory and file you get from extracting the Japanese ISO.
- `toolkit-template` directory downloaded from GitHub repository.
  (if you downloaded it as ZIP extract it and rename the directory to `toolkit-template`)
- `fine.exe` which was described above.

After adding those files tree listing of the `TMP` directory should look like this:
```
┌ TMP
│   ULUS10576.BIN
│   fine.exe
│   
├───jp
│   │   UMD_DATA.BIN
│   │   
│   └───PSP_GAME
│       └───(remaining Japanese ISO files)
│               
├───toolkit-template
│   │               
│   └───extra
│       └───(remaining template files)
│                   
└───us
    │   UMD_DATA.BIN
    │   
    └───PSP_GAME
        └───(remaining English ISO files)
```

# Extracting game files

If the above steps were done you can now run `ExtraSetupStep1.kt` script with IntelliJ IDEA
(found in `extra/src/main/kotlin/tl/extra/cli`).

This script will extract game files and print `Done` when completed, it'll take a while. If it fails delete
`%FE_PROJECT_BASE%/Fate/Unpack` directory, fix the issue and try to run it again.

# Preparing toolkit files

Now run `ExtraSetupStep2.kt` script.

This script will convert toolkit template into an actually usable toolkit files.
It will print `Done` when completed. If it fails delete `%FE_PROJECT_BASE%/Fate/_Extra Toolkit` directory,
fix the issue and try run it again.

# First build

You can now build the patch. Run `ExtraRepackager.kt` script (found in `extra/src/main/kotlin/tl/extra/patcher`).
First build will take longer.
If everything was set up correctly then after a while PPSSPP will open running patched version of Extra. This build will run
but won't have any translations, textures or patched interface files.

This script might be rerun any time to produce new build. In general, it should be rather resilient to errors so if something fails,
just fix the issue and rerun it. To perform full clean build delete `%FE_PROJECT_BASE%/Fate/_Extra Toolkit/build` and
`%FE_PROJECT_BASE%/Fate/_Extra Toolkit/im` directories before running it.

If the first build succeeds you can delete files from the `TMP` directory, they won't be needed anymore.

# Next steps

See next steps in the [Getting started (CCC)](https://github.com/ccc-tl/translation-tools/wiki/Getting-started-%28CCC%29#next-steps) guide as the same points apply.