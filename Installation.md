Ensure that the following packages are installed and available on your PATH:
 - Python 3.6+ (64 bit)
 - .NET framework version 4.7.1 (64 bit)

Steps:
 - Download and extract the Release.zip from this repository. 
 - Unpack the .zip file and start the chocoGUI.exe program.

--OR--

Requirements for building from source:
To build from source you'll need an up-to-date version of rust, visual studio 2019 with C# and C++.
Python 3.6+ 64 bit must be installed.
You must have the latest win64 nightly toolchain for rust.

Steps:
 - Download the source. 
 - Build all C++ projects in 'Release' mode in both x86 an x64 builds. 
 - Build chocoUI in Release mode.
 - Copy the C++ DLL files that were generated in the 'Release' directory to 'chocoGUI/bin/Release/' folder. 
 - Build the rust project in the 'chocoSocks/src/' folder. Copy the rust executable from 'chocoSocks/target/' to the chocoGUI/bin/Release/' folder.
 - Start the chocoGUI.exe program.
