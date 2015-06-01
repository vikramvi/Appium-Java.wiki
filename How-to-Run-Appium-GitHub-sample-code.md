###### Welcome to the Appium-Java wiki!

1. Clone repo https://github.com/appium/appium
2. Update submodules
3. Goto Eclipse and import sample code > examples > java >  junit 
   ( Refer to http://stackoverflow.com/questions/8611196/how-do-i-import-an-existing-directory-into-eclipse > Create an eclipse project in your existing dir:  answered Dec 23 '11 at 2:26 )
4. Convert Java to Maven ( http://stackoverflow.com/questions/2449461/convert-existing-eclipse-project-to-maven-project > answered Apr 10 '11 at 10:02 )
5. Right Click on project directory > Maven > Update Project > Force Update of Snapshots/Releases
6. Start appium server from Appium client

###### Android Test Cases
7. Running test cases on emulator 
7.1 Launch existing emulator from command line ( make sure you've at least 1 emulator configured )
7.2 Or add emulator info in Android Settings with mandatory values set App Path and Launch AVD
8. Connect real device to laptop and run test cases on it

###### iOS Test Cases
8. Configure Appium Client , chose iOS settings > Basic 
   Enter values for App Path and Force Device  ,Platform Version values

8.1 Running on actual device is not as easy as Android device

