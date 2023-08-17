The extension supports two ways to parse your project. You only need to use one of these options:
- [Build folder](https://github.com/intel/Edk2Code/wiki/Index-source-code#build-folder) (preferred)
- [Parse DSC file](https://github.com/intel/Edk2Code/wiki/Index-source-code#parse-dsc-file)

Build folder is the preferred way to parse your project. This is because it will get all the information required directly from your build folder.

# Build folder

First you need to have your project build using the build report and -Y COMPILE_INFO.

`build -p EmulatorPkg\EmulatorPkg.dsc -t VS2019 -a IA32 -Y COMPILE_INFO -y BuildReport.log`

This will generate [compile information](https://github.com/tianocore/edk2/commit/4ad7ea9c842289aed6ed519f9fce33cf37cfc2a9) in your build folder.

Once your project is compiled you can start to index your source with command `EDK2: Rebuild index database`:

![image](https://github.com/intel/Edk2Code/assets/62723455/a4ca4469-7092-4bb8-8c3a-70b28307d456)

then select `Reload from BUILD data`:

![image](https://github.com/intel/Edk2Code/assets/62723455/a711a6fc-7a02-4531-ba35-740c90dabd0f)

Select your `Build` folder and then select the compilation you want to index:

![image](https://github.com/intel/Edk2Code/assets/62723455/c34f1ce0-338b-4960-8ec4-6843a9a14ae7)

In previous image for example there are two compilations for EmulatorIA32 (VS2019 and VS2015).

Once a compilation is selected you will see a window with progress of the indexation:

![image](https://github.com/intel/Edk2Code/assets/62723455/00ee9808-e797-4b50-ab9d-97c6c735d1b7)

When process is completed you will see ready message in VSCODE status bar:

![image](https://github.com/intel/Edk2Code/assets/62723455/c9d6feac-e201-4df9-8901-59ed40641948)

# Parse DSC file

WIP
