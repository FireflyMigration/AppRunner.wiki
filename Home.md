# App Runner 

App Runner lets you run an application and send arguments to the application using .config (xml) file.

This exe can be used to load different applications or different versions of the same applications without having to define different short cuts or batch files. 


## How to use

The config file is an xml configuration file which includes the Application name to run, where to find it and the arguments to be sent to the application.

Under the userSettings there are three elements that you should specify:

1. ExeFile – the name of the .exe file you want to run:

<setting name="ExeFile" serializeAs="String">
              <value>**test.exe**</value>
 </setting>

2. WorkingDirectory – the path to the exe file 
<setting name="WorkingDirectory" serializeAs="String">
              <value>**c:\temp\deploy\v2\**</value>
</setting>

3. CommandLineArgs – argument you would like to send to the application 
<setting name="CommandLineArgs" serializeAs="String">
                <value>**"/ini=c:\temp\myini.ini"**<value/>
            </setting>

You can also create a shortcut and specify the command line argument in the short cut

 

