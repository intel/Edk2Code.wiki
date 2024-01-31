# Quick start
Most of the extension functionality will work out of the box on any given EDK project. However it will have the full set of features enabled when the source code its compiled and the Index database is loaded.

## Rebuild Index Database
Once you source code its compiled you create your workspace index with the following command from the [command palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette):

```
> EDK2: Rebuild index database
```

## Enable compile information

You can use the [compile information](https://github.com/tianocore/edk2/commit/4ad7ea9c842289aed6ed519f9fce33cf37cfc2a9) build feature from EDK2 to provide more build information to the extension. This is optional but recommended

To enable the compile information you need to enable the [build report flag](https://tianocore-docs.github.io/edk2-BuildSpecification/release-1.28/13_build_reports/#13-build-reports) in the EDK2 `build` command and set `-Y COMPILE_INFO`. You can check more information about EDK build process [here](https://github.com/tianocore/tianocore.github.io/wiki/Windows-systems#build)

For example, if you want to build `EmulatorPkg` from EDK2 source, your build command will look like this:

`build -p EmulatorPkg\EmulatorPkg.dsc -t VS2019 -a IA32 -Y COMPILE_INFO -y BuildReport.log`

This will generate [compile information](https://github.com/tianocore/edk2/commit/4ad7ea9c842289aed6ed519f9fce33cf37cfc2a9) in your build folder.

`-Y COMPILE_INFO -y BuildReport.log` will add to your build folder the `CompileInfo` folder:

`x:\Edk2\Build\EmulatorIA32\DEBUG_VS2019\CompileInfo`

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


# Files produced after parsing

After parsing is completed, some files will be created in `.edkCode` folder on your workspace.

## .ignore
This is a list of all your the files in your source that were not used during compilation. The generation of this file can be disabled in the extension settings. This file is used by VSCODE to ignore unused files. You can toggle the use of .ignore file in search:

![Search ignore](https://github.com/intel/Edk2Code/assets/62723455/d0485a5e-d53e-4a09-b17d-34c056a382b9)

## compile_commands.json
This is the [compilation database](https://clang.llvm.org/docs/JSONCompilationDatabase.html) generated during build process. You can setup your [C/C++ VSCODE plugging](https://code.visualstudio.com/docs/cpp/faq-cpp#_how-do-i-get-intellisense-to-work-correctly) to use this compilation database to get better C parsing.

You can setup your compile commands as `${workspaceFolder}\.edkCode\compile_commands.json` as:

![Compile commands](https://github.com/intel/Edk2Code/assets/62723455/b7e65859-f1ce-4409-badf-7efd5b6b96c2)

The EDK2Code extension will detect if `compile_commands.json` exists and will prompt the user to update the configuration

## cscope.files
This is the list of all your files used in compilation. This file is used by [Cscope](https://cscope.sourceforge.net) to help provide C definitions.

