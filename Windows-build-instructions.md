Requirements: 

* Visual Studio 2017 (Community Edition, during installation enable the Workload "Desktop development with C++")
* Qt 5.12.9
* CMake 3.19.2
* Git

`Create a new folder` (due to path length restrictions on windows it should be placed very low in the folder hierarchy)

```
C:\M2aiaWorkdir
```

`Open a terminal` and follow the instructions.

```
cd C:\M2aiaWorkdir
mkdir M2aia-superbuild

git clone https://github.com/mitk/mitk
git clone https://github.com/jtfcordes/m2aia

cd mitk
git checkout snapshots/2020-12-21
git apply ../m2aia/Patch/patchMitk.diff
```

`Open CMake`

* Set "Where is the source code" to C:/M2aiaWorkdir/mitk
* Set "Where to build the binaries" to C:/M2aiaWorkdir/M2aia-superbuild

`Run "Configure"`

Specify the generator and set it to "Visual Studio 15 2017".
Set the optional platform "x64"

`Click "Finish"`

An error may occur. You may be ask for the Qt directory. Set it e.g. to C:/Qt/5.12.9/msvc2017_64/lib/cmake/Qt5

Now set the additional changes to the CMake configuration.

* MITK_USE_Boost_LIBRARIES add 'filesystem'
* MITK_EXTENSION_DIRS add 'C:/M2aiaWorkdir/m2aia'
* enable MITK_USE_MatchPoint (may require to enable the "Advanced checkbox" in CMake)

`Run "Generate"`

`Click "Open Project"`

`Build the BUILD_ALL target` (may take some time)

`Open CMake`

* Set "Where to build the binaries" to C:/M2aiaWorkdir/M2aia-superbuild/MITK-build

* and enable MITK_BUILD_APP_M2aia

Run "Generate"

`Click "Open Project"`

Now you can start development. https://docs.mitk.org/nightly/FirstSteps.html