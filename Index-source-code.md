The extension supports two ways to parse your project. You only need to use one of these options:
- [Build folder](https://github.com/intel/Edk2Code/wiki/Index-source-code#build-folder) (preferred)
- [Parse DSC file](https://github.com/intel/Edk2Code/wiki/Index-source-code#parse-dsc-file)

Build folder is the preferred way to parse your project. This is because it will get all the information required directly from your build folder.

# Build folder

This method requires two steps. First you need to compile your project and then rebuild the Edk2Code index.

## 1 Enable compile information in your build
First you need to have your project build using the build report and `-y BuildReport.log -Y COMPILE_INFO`. You can check more information about EDK build process [here](https://github.com/tianocore/tianocore.github.io/wiki/Windows-systems#build).
> `-y BuildReport.log -Y COMPILE_INFO` its optional but recommended as it enables more functionality in the extension.

For example, if you want to build `EmulatorPkg` from EDK2 source, your build command will look like this:

`build -p EmulatorPkg\EmulatorPkg.dsc -t VS2019 -a IA32 -y BuildReport.log -Y COMPILE_INFO`

This will generate [compile information](https://github.com/tianocore/edk2/commit/4ad7ea9c842289aed6ed519f9fce33cf37cfc2a9) in your build folder.

`-Y COMPILE_INFO -y BuildReport.log` will add to your build folder the `CompileInfo` folder:

`x:\Edk2\Build\EmulatorIA32\DEBUG_VS2019\CompileInfo`

## 2 Rebuild source Index

Once your project is compiled you can start to index your source with command `EDK2: Rebuild index database`:

![image](https://github.com/intel/Edk2Code/assets/62723455/a4ca4469-7092-4bb8-8c3a-70b28307d456)

then select `Reload from BUILD data`:

![image](https://github.com/intel/Edk2Code/assets/62723455/a711a6fc-7a02-4531-ba35-740c90dabd0f)

Select your `Build` folder and then select the compilation you want to index:

`x:\Edk2\Build`

![image](https://github.com/intel/Edk2Code/assets/62723455/c34f1ce0-338b-4960-8ec4-6843a9a14ae7)

In previous image for example there are two compilations for EmulatorIA32 (VS2019 and VS2015).

Once a compilation is selected you will see a window with progress of the indexation:

![image](https://github.com/intel/Edk2Code/assets/62723455/00ee9808-e797-4b50-ab9d-97c6c735d1b7)

When process is completed you will see ready message in VSCODE status bar:

![image](https://github.com/intel/Edk2Code/assets/62723455/c9d6feac-e201-4df9-8901-59ed40641948)

After Index has been created you can [enable the `Compile commands`](https://github.com/intel/Edk2Code/wiki/Index-source-code#compile_commandsjson) settings of your C/C++ Extension 

# Parse DSC file

Use this Index method only if for some reason you are not able to use the [Build folder method](https://github.com/intel/Edk2Code/wiki/Index-source-code#build-folder). This method allows you to index your source code without compiling it. However, it requires more configuration.

Execute command `EDK2: Rebuild index database`:

![image](https://github.com/intel/Edk2Code/assets/62723455/a4ca4469-7092-4bb8-8c3a-70b28307d456)

And select `Reload from DSC file`:

![image](https://github.com/intel/Edk2Code/assets/62723455/fecb5af4-649f-43d4-a93e-861a524f87fa)

Then select your main DSC file. After DSC file is parsed, you will see a window with the missing DEFINES. You need to populate as much as you can to get acurate results:

![image](https://github.com/intel/Edk2Code/assets/62723455/3006be05-3477-45cb-809e-59c4d232a32c)

You can click the names of the definitions to see a search query and get examples on where the definition was used.

You also could see some defines used in paths like:

![image](https://github.com/intel/Edk2Code/assets/62723455/76a3306f-8afb-47e1-89d4-e05ddb934c7c)

Here you need to select a path in the select box so see some examples of the possible values of the missing definition:

![image](https://github.com/intel/Edk2Code/assets/62723455/8fefab49-f056-46c9-920c-7e73e52ebf86)

Once you populate the DEFINE list, you can press ![image](https://github.com/intel/Edk2Code/assets/62723455/059a5a79-4d81-4e62-8380-514f9e00e8b7) button to parser the DSC file again. This time other missing definitions can appear. Continue with this until you are happy with the number of missing definitions. Then click ![image](https://github.com/intel/Edk2Code/assets/62723455/1278ba1e-2dbd-4699-8e7b-a6dd31553895) button and the full code indexing will start.

# Files produced after parsing

After parsing is completed, some files will be created in your base folder.

## .ignore
This is a list of all your the files in your source that were not used during compilation. The generation of this file can be disabled in the extension settings. This file is used by VSCODE to ignore unused files. You can toggle the use of .ignore file in search:

![Search ignore](https://github.com/intel/Edk2Code/assets/62723455/d0485a5e-d53e-4a09-b17d-34c056a382b9)

## compile_commands.json
This is the [compilation database](https://clang.llvm.org/docs/JSONCompilationDatabase.html) generated during build process. You can setup your [C/C++ VSCODE plugging](https://code.visualstudio.com/docs/cpp/faq-cpp#_how-do-i-get-intellisense-to-work-correctly) to use this compilation database to get better C parsing.

You can setup your compile commands as `${workspaceFolder}\compile_commands.json` as:

![Compile commands](https://github.com/intel/Edk2Code/assets/62723455/a7dc63af-8e8e-4165-8f46-7369f61d11e9)

After configured, you should see in your `.vscode` folder of your workspace a file called `c_cpp_properties.json` like this:

``` json
{
    "configurations": [
        {
            "name": "Win32",
            "includePath": [
                "${workspaceFolder}/**"
            ],
            "defines": [
                "_DEBUG",
                "UNICODE",
                "_UNICODE"
            ],
            "windowsSdkVersion": "10.0.19041.0",
            "compilerPath": "cl.exe",
            "cStandard": "c17",
            "cppStandard": "c++17",
            "intelliSenseMode": "windows-msvc-x64",
            "browse": {
                "databaseFilename": ""
            },
            "compileCommands": "${workspaceFolder}\\compile_commands.json"
        }
    ],
    "version": 4
}
```

## cscope.files
This is the list of all your files used in compilation. This file is used by [Cscope](https://cscope.sourceforge.net) to help provide C definitions.
EDK2 Files not included in `cscope.files` will show a warning message in status bar indicating that are `not used in current context`.

`cscope.files` will be generated based on your build folder or inffered from your selected DSC file; it depends on the [index method](https://github.com/intel/Edk2Code/wiki/Index-source-code) you selected.