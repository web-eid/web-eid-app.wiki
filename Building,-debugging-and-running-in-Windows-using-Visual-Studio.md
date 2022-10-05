CMake has become more and more integrated with Visual Studio over the past few releases. When using recent Visual Studio (at least VS 2022 version 17.3.5 required), you can open the CMake project by simply opening the root folder that contains `CMakeLists.txt`. You need to have _C++ CMake tools for Windows_ installed as part of the _Desktop development with C++_ workload. See further instructions [here](https://learn.microsoft.com/en-us/cpp/build/cmake-projects-in-visual-studio?view=msvc-170).

Additionally, CMake needs to know the location of the Qt installation. Proceed as described [here](https://stackoverflow.com/questions/57897644/linking-qt-app-with-cmake-and-visual-studio):

- Right click the `CMakeList.txt` file in Visual Studio Solution Explorer and select _CMake Settings_
- Then click on _Edit JSON_ in the top right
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

Next, to debug or run the application, the Qt DLLs need to be copied to the output folder as described [here](https://codeschnipsel.org/deploy-qt6-dlls-on-build-time-win-cmake/). Open a Git Bash (or any other) shell in the `out/build/x64-Debug/src/app` directory and run  
```sh
/c/Qt/6.2.4/msvc2019_64/bin/windeployqt.exe web-eid.exe --dir .
```

Finally, to specify program arguments during debugging, proceed as described [here](https://devblogs.microsoft.com/cppblog/cmake-support-in-visual-studio/#debug-code):

- Select _Debug_ > _Debug and launch settings for web-eid_ from the Visual Studio main menu
- Add the `args` line to the JSON file (note the double quoting of JSON-in-JSON):
    ```json
      "name": "web-eid.exe (src\\app\\web-eid.exe) with arguments",
      "args": ["-c get-signing-certificate \"{\\\"origin\\\": \\\"https://web-eid.eu\\\"}\""]
    ```
    - or, to test signing:
      ```json
        "args": ["-c sign \"{\\\"origin\\\": \\\"https://web-eid.eu\\\", \\\"hash\\\": \\\"eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4\\\", \\\"hashFunction\\\": \\\"SHA-384\\\", \\\"certificate\\\": \\\"<base64-encoded signing certificate>\\\"}\""]
      ```