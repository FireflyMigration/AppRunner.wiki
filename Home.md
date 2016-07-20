# App Runner 

App Runner lets you run an application and send arguments to the application using .config (xml) file.


## How to use

The config file is an xml configuration file.

Under the userSettings there are three elements that you should specify:

ExeFile – the name of the .exe file you want to run (e.g. MyApp.exe)

WorkingDirectory – the path to the exe file (e.g C:\Temp\)

CommandLineArgs – argument you would like to send to the application (e.g /ini=c:\temp\Myini.ini)

You can also create a shortcut and specify the command line argument in the short cut

 

