To enable the visual style, all you need to do is create an  "app.manifest" file. 
This file must then be selected in the Project Settings -> Manifest. So that it is compiled into the application. Of course, this only applies to Framework 3.0. This is not possible with Framework 2.X. Here, however, it is still possible to create a separate manifest and then use MT.exe to embed the manifest in the Executable.
The manifest-file looks like this:
```xml
<assembly manifestVersion="1.0" xmlns="urn:schemas-microsoft-com:asm.v1">
  <assemblyIdentity version="1.0.0.0" name="MyApplication.app"/>
  <trustInfo xmlns="urn:schemas-microsoft-com:asm.v2">
    <security>
      <requestedPrivileges xmlns="urn:schemas-microsoft-com:asm.v3">
       <requestedExecutionLevel level="asInvoker" uiAccess="false" />
      </requestedPrivileges>
    </security>
  </trustInfo>
<compatibility xmlns="urn:schemas-microsoft-com:compatibility.v1">
    <application>
   </application>
  </compatibility>
 <dependency>
    <dependentAssembly>
      <assemblyIdentity
          type="win32"
          name="Microsoft.Windows.Common-Controls"
          version="6.0.0.0"
          processorArchitecture="*"
          publicKeyToken="6595b64144ccf1df"
          language="*"
        />
    </dependentAssembly>
  </dependency>


</assembly>
```
### Use MT.EXE to update the Manifest.
* Save the manifest-file in the publish directory with ending ".manifest". In this example "DIGAAppSetup.manifest" the Executable has the name "DIGAAppSetup.exe".
* Open the Developer Console and change into the publish - folder.
* Execute the command below.
```cmd
mt -manifest DIGAAppSetup.manifest -outputresource:DIGAAppSetup.exe;#1
```

# Application with Styling enabled.
If the application contains the Manifest it looks like this.

![Application with Style](https://github.com/ITAgnesmeyer/CoreWindowsWrapper/blob/master/Pitures/Visual_Style_Styled.JPG)

# Application with Styling disabled.
If you do not use MT.exe or do not include app.manifest in your Project. The application looks like this.

![Application with Style](https://github.com/ITAgnesmeyer/CoreWindowsWrapper/blob/master/Pitures/Visual_Style_no_Style.JPG)



