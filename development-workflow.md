- Needed tools : 
* Microsoft visual Studio 2022
* Github desktop

- Regular and continuous development:
Using github desktop, clone the repository on your computer.
Start doing development and modifications using visual studio 2022.
Use github desktop to track your changes.
Commit as soon have you have made de consistent development.
Push as soon as a feature is fully or partially usable.

Upon push of a new version, the "automatic build & test" action will be triggered. The action will build the project on the github server, and execute the unit tests.

If it's relevant to release a new version, Create a Release tag indicating the new version number ex: "0.0.2.1". Creating a tag will trigger
the automatic build of this release.
If the build is successfull, you can download the output package (which should be named with the new version), and upload it in the release page besides the source code.

