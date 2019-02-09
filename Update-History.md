# Update History
## WPF Versions
### 0.5.4, Feb 09 2019
* fixed UI for device which is not standard resolution
### 0.5.3, Feb 08 2019
* fixed volume control equation, final output volume may be louder than previous versions.
* fixed relative volume for each session, relative can modify session volume between x0.5~x2.
* changed master volume as slider from progress bar
* changed default value of master volume interval to 0.05 from 0.1
* changed session panel to stackpanel from grid
* added relative bar on session panel
* added ExcList on settings
* minor updates for code efficiency
### 0.5.2, 08/02/2019
* changed to add all sessions to view page 
* changed to slower dev panel update
* changed help page up to date
* minor updates for processing power efficiency
### 0.5.1, 07/02/2019
* changed default AC interval to 15ms from 3ms
### 0.5.0, 07/02/2019
* changed some update methods to event driven, now only active sessions are added to view page, and removed when it expired
* changed default AC interval to 3ms from 33ms
* changed default Average time to 3000ms from 8000ms
* changed default UI update interval to 100ms from 250ms
* changed update intervals to double from int
* changed update average params when config is changed 
* added debug panel on main View page
* minor updates for code efficiency
### 0.4.4, 06/02/2019
* changed term of Base level to Target level
* changed default number on session when not detailed to average peak from volume
* changed to unset auto included flag for excluded processes
* changed log page, help window, license window design
* added average peak bar on peak bar
* some minor updates
### 0.4.3, 05/02/2019
* added wiki link to open browser or to copy to clipboard on help page
* some minor updates
### 0.4.2, 02/02/2019
* fixed to set process priority at startup
* changed main page UI. customized slider and progress bars
### 0.4.1, 24/01/2019
* fixed tab select event to relocate window for each tab items
* added test -self signed- code signing
### 0.4.0, 21/01/2019
* removed test -self signed- code signing, temporal
* fixed incorrect installer and portable package issue. now app would be installed correctly.
### 0.3.12, 21/01/2019
* added test -self signed- code signing
### 0.3.11, 20/01/2019
* changed log directory to %appdata% from %userprofile%
### 0.3.10, 20/01/19
* changed process priority selecter – normal, above, high. default is high.
* changed to don’t set volume 0.01 on newly added session.
* changed some default values on setting
### 0.3.9-P, 21/11/2018
* added ProcessPriorityAboveNormal feature
### 0.3.8-P, 19/11/2018
* exclude winform project on build process
* fixed improper operation on config page
### 0.3.7-B, 15/7/2018
* fixed main title to show app version
### 0.3.6-B, 15/7/2018
* added ‘audacity’ to exclude list
* changed main title to show app version
### 0.3.5-B, 04/30/2018
* added ‘obs64’ to exclude list
* changed default volume would be untouched when recognized a new session is in excluded list
### 0.3.4-B, 04/15/2018
* fixed which changing master volume when adjust session volume
### 0.3.3-B, 03/31/2018
* fixed some bugs along windows updates
### 0.3.2-A, 11/20/2017
* changing main window and combined configuration
### 0.3.1-B, 11/12/2017
* handled delay when register run at windows start up option
### 0.3.0-B, 11/7/2017
* conversion to WPF
## Winform Versions
### 0.2.11-A, 10/27/2017 - Last winform version
* deleted mouse wheel control on session tab temporarily
* fixed mousewheel event on main window, master volume is only controlled on master tab from now on
### 0.2.10-A, 10/27/2017
* changed session update data
### 0.2.9-B, 10/26/2017 - Last released winform version
* versioning for pre-release
### 0.2.9-A, 10/25/2017
* removed process check because of cpu usage impact, this results that shows unhandled sessions such as windows edge.
### 0.2.8-A, 10/24/2017
* fixed keeping expired session after rs3 update
* fixed internal exceptions
### 0.2.7-A, 10/23/2017
* fixed bug for win10 rs3 compatibility
### 0.2.6-B, 10/19/2017
* Exclude JLDevPack from project
* added installer UI
### 0.2.5-P, 10/9/2017
* fixed bug on multi-monitor environment
* changed treeview on devicemap
### 0.2.4-P, 9/30/2017
* added exclude list that contains ‘amddvr’, ‘ShellExperienceHost’ for game recording
* minor change of icon
### 0.2.3-B, 9/25/2017
* added to set initial volume of new session
### 0.2.2-B, 9/24/2017
* chance order of first update of device map
* change icon
* change installer to wix
### 0.2.1.2, 9/19/2017
* make setup
### 0.2.1.0, 9/18/2017
* reducing application size
### 0.2.0.2, 9/18/2017
* changed icon from HI
* changed license
### 0.1.5.2, 9/14/2017
* added device map, exception handling
* change core audio api to cscore from vannatech
* change license page for core audio api
### 0.1.5.1, 9/14/2017
* classification, exception handling
### 0.1.4-BETA, 9/10/2017
* added checking for running instance
* changed icon temporally
### 0.1.4-BETA, 9/9/2017
* added reset to default button on config
* added line counter to logger, file log will not exceed 3000 lines
* changed storing type of VFunction.Func
### 0.1.3-BETA, 9/4/2017
* fixed wndproc paint delay bug 
* fixed logging bug
* fixed config submit delay
* fixed function for acceptable rate
* fixed title bar bug for clickable area to move a form
### 0.1.3-BETA, 9/3/2017
* fixed log file deletion bug
### 0.1.3-BETA, 9/2/2017
* added form update delay for reduce flickering
* added help page
* fixed labelmode bug on session tab
* added color set
### 0.1.2-BETA, 8/31/2017
* added license page
### 0.1.1-BETA, 8/30/2017
* added function None
* changed some default values
* fixed disappeared original function
* fixed sudden closing of app - testing
### 0.1-BETA, 8/28/2017
* partially fixed consumes too much cpu usage caused by changing core audio api, reason is known.
* changed audio classes to non static to reduce cpu usage
### 0.1-BETA, 8/27/2017
* Make GitHub repo and link to sourceforce
* changed core audio library to vannatech from naudio because license problem.
* the app and it substances are licensed with MIT license