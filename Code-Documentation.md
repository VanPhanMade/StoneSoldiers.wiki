# Overview
The pages below outline the code systems used in Stone Soldiers, with systems and their relationships explained. Documentation of systems and changes are organized on a per scene basis.

<h3> Scenes </h3>
<ul>
   <li><a href="https://github.com/VanPhanMade/StoneSoldiers/wiki/Main-Menu-Scene">Main Menu Scene</a></li>
   <li><a href="https://github.com/VanPhanMade/StoneSoldiers/wiki/Unit-Selection-SinglePlayer-Scene">Unit Selection Single Player</a></li>
</ul>

<h3> Relevant system versions and downloads </h3>
<ul>
   <li>It is STRONGLY advised for any developers working on any code, that they use Rider as their IDE: <a href="https://www.jetbrains.com/rider/buy/?section=personal&billing=yearly"> Rider Download Page </a> With seats being provided by the company Crossing Worlds Entertainment LLC. For full setup, open Rider -> Settings in the top left drop down -> Unreal Engine under languages and frameworks ( Not the instance under C++ ) -> Manual Installation for RiderLink in Engine. In Unreal Engine: Edit -> Editor Preferences -> Source Code -> Change your IDE to Rider ( not Rider UProject ). Additionally, while in editor preferences, navigate to live coding and disable it. </li>

   <li>The project is built in Unreal Engine 5.4.4: <a href="https://www.unrealengine.com/en-US/download"> Unreal Engine Download </a>. </li>

   <li>When cloning the project down from the repository for the first time, generate the binaries from source: Right click on .uproject -> Show more options -> Generate Visual Studios Projects. If the .uproject is not blue, there is an association error: <a href="https://www.youtube.com/watch?v=oab2DOixFs8&t=177s"> Association error fix </a>.</li>

   <li>Music is centralized in FMOD 2.03.07: <a href="https://www.fmod.com/download#fmodstudio"> Download studio not FMOD for Unreal </a>. For audio engineers, changes to the project's Fmod are located in a separate repo: <a href="https://github.com/VanPhanMade/StoneSoldiersFMOD"> FMod Repo </a>. </li>

![FMODVersions](https://github.com/user-attachments/assets/c6c34baa-7f3a-4b9f-880b-cffea518fa52)


   <li>We are using the standard MSVC toolchain used for Unreal Engine C++. Engineers will need to navigate to: Visual Studios Installer -> Modify the Current VS -> Individual Components -> MSVC v 143 - VS 2022 C++ x64/x86 build tools (v14.38-17.8)</a>. </li> 

   <li>Not required but strongly recommended to use <a href="https://desktop.github.com/download/"> Git Desktop </a> for interfacing version control commands using GitHub. </li> 

   <li>For plugins, already built binaries are provided for any loading issues: <a href="https://drive.google.com/drive/folders/17cd-PhWVvPtkyRUgBkSps14F7mZzQ0WH?usp=sharing"> Plugins </a>. FMOD binaries can be downloaded from website. 
</li> 


</ul>

<h3> C++ Coding Standards </h3>
<ul>
   <li>When working on a new feature, create a new branch. When changes are complete, create an appropriate merge request as needed, where you must assign one of the leads to as an assignee to review your MR. </li>
   <li>Deliverables included in pull request are, and not limited to: Screenshots/gifs insuring that the implementation works in the build, confirmation that changes can be received and tested by another developer, and a link to relevant documentation of new features/changes. </li>
   <li>For a majority of coding standards in C++ please refer to Unreal's C++ standards: <a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine"> Unreal C++ Standards </a></li>
   <li>Coding changes must be able to be demonstrate that they work in the build and not just the editor instance of the game.</li>
   <li>Additional reading for design patterns: <a href="https://refactoring.guru/design-patterns"> Refactoring Guru </a> </li>
</ul>

<h3> Additional Resources/Tools </h3>
<ul>
<li>Developers should be aware that audio manipulation is handled in FMOD: <a href="https://www.fmod.com/docs/2.03/unreal/welcome.html"> FMOD Unreal Documentation </a></li>
<li>Map generation is currently handled in a tool developed in Godot, which writes the map into a json for our project to read. </a></li>
<li>Other external resources (localization files, campaign units, saves) should all be located in the Data folder, located in the content folder of the project root. </a></li>
<li>Located in the levels folder is a Design_Tests folder, for levels used to test singular features in a closed environment. </a></li>
<li>Additional reading for Unreal's delegates: <a href="https://benui.ca/unreal/delegates-advanced/"> Unreal C++ Delegates </a> </li>
</ul>