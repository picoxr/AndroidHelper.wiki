### void androidLockScreen()  
Lock the screen. You need to modify main activity in AndroidManifest.xml to ``com.picovr.androidhelper.MainActivity``   
**parameter:**  
null    
**return:**  
null  

### void androidUnLockScreen()  
Unlock the screen.          
**parameter:**  
null  
**return:**  
null  

### void acquireWakeLock()  
Request a WakeLock.          
**parameter:**  
null  
**return:**  
null  

### void acquireWakeLock(Long timeout)  
Request a WakeLock, unlock automatically after timeout.          
**parameter:**  
timeout: the allowed maximal time for device to stay locked.
**return:**  
null  

### void releaseWakeLock()  
Deactivate WakeLock.          
**parameter:**  
null  
**return:**  
null  

### void setPropSleep(String time)  
Sets System Sleep Timeout.          
**parameter:**  
time: timeout duration in seconds.
**return:**  
null  

### void setPropScreenOff(String time)  
Sets Screen Off Timeout.          
**parameter:**  
time: timeout duration in seconds. 
**return:**  
null  

### void androidShutDown()  
Shutdown the system.          
**parameter:**  
null  
**return:**  
null  

### void androidReBoot()  
Reboot the system.          
**parameter:**  
null  
**return:**  
null  