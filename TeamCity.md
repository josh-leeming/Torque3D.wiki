### Required
* [TeamCity](http://www.jetbrains.com/teamcity/download/) 8.1+
* [TeamCity Build Agent CMake plugin](https://teamcity.jetbrains.com/project.html?projectId=TeamCityPluginsByJetBrains_CMakePlugin) _Login as Guest to download_ 8.1+
* [CMake](http://www.cmake.org/download/) 2.8.9+

### Configuration

Example config for "Stock" [Torque3D](https://github.com/GarageGames/Torque3D) development branch running the excellent [T3DBones](https://github.com/eightyeight/t3d-bones) template, and producing the artefact "Stock.zip" containing the compiled game.

* Create Project:
  * Add the subproject "Torque3D" to the \<root project\>
* Setup GIT VCS roots:
  * Goto Project Settings -> VCS Roots and add a new _VCS Root_ with the following config:
    * `VCS root name: StockTorque_development` 
    * `Fetch URL: https://github.com/GarageGames/Torque3D.git` 
    * `Default branch: refs/heads/development`
  * Add a new _VCS Root_ with the following config:
    * `VCS root name: T3d_bones_master` 
    * `Fetch URL: https://github.com/eightyeight/t3d-bones.git` 
    * `Default branch: refs/heads/master`
* Setup "Stock" Build Configuration
  * Goto Project Settings -> General Settings and add a new _Build Configuration_ named "Stock"
    * `Artefacts paths: My Projects\Stock\game => Stock.zip`
  * Goto Build Configuration Settings -> Version Control Settings
    * Attach to _StockTorque_development_
    * Attach to _T3d_bones_master_ with the checkout rule _./Templates/T3DBones/game_
  * Goto Build Configuration Settings -> Build Steps
    * Create a Command Line build step to perform `xcopy Templates\Full\*.bat Templates\T3DBones /i`. CMake attempts to copy these files so it helps if they're there. Alternatively you can modify torque3d.cmake
    * Create a CMake configure build step and add the following additional parameters: `-DTORQUE_APP_NAME=Stock -DTORQUE_TEMPLATE=T3DBones -DTORQUE_SFX_VORBIS=On -DTORQUE_THEORA=On` (Under advanced options) Build Type: `Release`
    * Create a MSBuild build step. Build path is `INSTALL.vcxproj` and depending on the build type from the previous step; Command Line params: `/p:Configuration=Release` (Under advanced options)
* Run


