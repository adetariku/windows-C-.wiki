
[VISUAL STUDIO 2019] UNABLE TO START PROGRAM [PROJECTNAME].dll .... PROJECTNAME.dll IS NOT A VALID WIN32 APPLICATION.

SOLVED. Make sure you are running a .exe program in your project. A .dll cannot run by itself. If there are multiple projects in one project solution right click on a project with .exe and select <<set it as a Startup Project>>. The solution provided [at](https://stackoverflow.com/questions/12119333/visual-studio-2010-unable-to-start-program-dll/12119375) page works perfectly. 