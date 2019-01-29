# Virus False Positive
**SOME ANTI-VIRUSES MARKS WALE(later than 0.3.4) AS FALSE POSITIVE. The app is COMFIRMED AS VIRUS FREE via full analysis by F-Secure and BitDefender. _Jan 25, 2019._**

# Recording volume is too low
This is occurred because Wale controls recorder's recording volume too. I'm planned to add the feature about user controllable exclude list. Before than, please let me know the name of process you are using to record.
### Temporary solution
1. Open Wale and get the name of the app which you use.
2. Open new issue on [Issues](https://github.com/catright/Wale/issues) page to let me know. I'll add them to internal exclude list.

# Fail of Audio device
**Not reported currently after windows version 1709(16299.192) or later**
### Temporary solution
1. Right click to start menu.
2. Click run
3. Type service.msc and click OK
4. Find and double click 'Windows Audio' service.
5. Go to Recovery tab.
6. Select 'Restart the Service' on Subsequent failures and check 'Enable actions for stops with error.' check box.
7. Click OK