### String getPUIVersion()
Get PUI version of device.        
**return:**       
PUI version, e.g. 3.4.0.

-----
### String getDeviceType()
Get type of device.     
**return:**  
Device type, e.g. Pico G2.

-----
### String getSN()
Get serial number of device.       
**return:**  
Serial number, e.g. PA7940MGD4120145B.

-----
### void silentInstall(String apkpath, String packagename) (*)   
Install the application without user interaction.    
**parameter:**    
apkpath: the path of the APK you want to install;    
packagename: the package name of your current application, not the package name of the application being installed.        

-----
### void silentUninstall(String packagename) (*)
Uninstall the application without user interaction.    
**parameter:**  
packagename: package name of the application you want to uninstall.

-----
### void killApp(String packagename) (*)
Kill the application.    
**parameter:**  
packagename: package name of the application you want to kill.    

-----  
### void launchBrowser(int browser, String link)  
Call specified browser to open the link.  
**parameter:**  
browser: 0: PUI built-in browser.  
&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp1: WebVR browser.  
&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp2: Firefox VR browser.  
link: the link to open.  

-----  
### void launchBrowserWithLinkInFile(int browser, String filePath)  
Call WebVR browser to open the link in the file.  
**parameter:**  
browser: 0: PUI built-in browser.  
         1: WebVR browser.  
         2: Firefox VR browser.  
filePath: the config file path.  

-----
### void goToApp(String packagename)
Start an application.    
**parameter:**  
packagename: package name of the application you want to open.    

-----
### void startVRShell(Int way, String[] args)
Launch Android 2D application.   
2D applications that are launched using this interface have higher resolution than 2D applications that are normally launched, and can also use VR input methods.   
**parameter:**  
way=0, laungh with ComponentName, args is an array of length 2 consisting of PackageName and ClassName;        
way=1, launch with PackageName, args is an array of length 1 consisting of PackageName;   
way=2, launch with Action, args is an array of length 1 consisting of Action.           

-----
### String getAppList()  
Get a list of installed applications in JSON format.           
**return:**  
List of installed applications. 

-----
### void registerHomeReceiver()  
Register the receiver for Home event broadcast.    

-----
### void unregisterHomeReceiver()  
Unregister the receiver for Home event broadcast.    

-----
### void openRecenterApp()  
Adjust startup calibration application.      

-----
### void installApp(String apkPath)  
Install the application. 
Unlike ``silentInstall`` interface, ``installApp`` will call up Android installation UI,
Click "Install" button to complete the installation.    
**parameter:**  
apkpath: the path of the APK you want to install.   

-----
### boolean setSystemProp(String key, String value)
Set specified system property.
**parameter:**
key: The key of property.    
value: The attribute for this property.  
**return:**  
Return true if set it successfully, return false otherwise.

-----
### String getSystemProp(String key, String defaultValue)
Get specific system property.  
**parameter:**  
key: The key of property.  
defaultValue: The value to return if get the prop failed.
**return:**  
The value of the specified key.  