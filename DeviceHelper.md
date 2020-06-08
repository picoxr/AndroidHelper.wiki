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
### void launch(String filePath) (*)
Call WebVR browser to open the link in the file.    
**parameter:**  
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
### String getAppsString()  
Get a name list of installed applications.         
**return:**  
Name list of installed applications. 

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