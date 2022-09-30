When using Visual Studio (at least VS 2022 version 17.3.5 required), you can open the CMake project by simply opening the root folder that contains the `CMakeLists.txt`. CMake has become more and more integrated with Visual Studio over the past few releases. You need to have _C++ CMake tools for Windows_ installed as part of the _Desktop development with C++_ workload. See further instructions [here](https://learn.microsoft.com/en-us/cpp/build/cmake-projects-in-visual-studio?view=msvc-170).

Additionally, CMake needs to know the location of the Qt installation. Proceed as described [here](https://stackoverflow.com/questions/57897644/linking-qt-app-with-cmake-and-visual-studio):

- Right click the CMakeList file in Visual Studio and select "CMake Settings"
- Then click on "Edit JSON" in the top right
- Add the `CMAKE_PREFIX_PATH` CMake variable to the JSON file:
    ```json
      "ctestCommandArgs": "",
      "variables": [
        {
          "name": "CMAKE_PREFIX_PATH",
          "value": "C:\\Qt\\6.2.4\\msvc2019_64",
          "type": "STRING"
        }
      ]
    ```

Finally, to debug or run the application, the Qt DLLs need to be copied to the output folder as described [here](https://codeschnipsel.org/deploy-qt6-dlls-on-build-time-win-cmake/).

Open a Git Bash (or any other) shell in the `out/build/x64-Debug/src/app` directory and run  
```sh
/c/Qt/6.2.4/msvc2019_64/bin/windeployqt.exe web-eid.exe --dir .
```