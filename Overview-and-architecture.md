# Introduction
 
In Android every application operates in a basic sandbox and is prevented from accessing additional services that require users consent. These services can only be accessed if users allows the application to use them. Granting of permission is static and can only be done at the time of the installation of the application. Android security model leaves most of the hard work for security related approach to the user.
 
SeraphimDroid aims to provide detailed explanation and documentation on the permission that android application uses. Some of the permission could cause harm to user’s money and data, SeraphimDroid alerts the user about such application using the heuristics based on the permission that application uses. SeraphimDroid will also evolve to provide a system for blocking access to premium services without user’s permission.
 
Although the android architecture provides a more than solid platform which is secure and at the same time robust but there are few bits that are not included in the default android systems. Android has a layered architecture and the each process runs separately from one another in its own sandbox but this doesn’t ensure the protection of the device from all the privacy attacks and clearly not from device theft. SeraphimDroid was developed keeping in mind only the looped aspect of the Android security architecture and was focused on securing user from losing money and giving a documentation of permissions, but it has been evolved to an anti-theft and privacy protecting application.
 
The Application Locker has been introduced which is a privacy enhancement. As the title suggest it will put a lock over applications which user choose to lock. It will deny access to those application to other people in case the passcode entered is incorrect.
 
Another such useful enhancement is Geo-Fencing. An anti-theft advancement for the application. It allows the user to create a virtual fencing for the user’s device and if the device moves out of the fencing, it is assumed that the device is being stolen and it starts performing operations such as locking the device, wiping data, ringing siren etc. to protect itself. Of course user could control which operation to enable and not to enable. This looks quite complete but in case users forgets to enable fencing he still has to power to perform these operation which could be triggered using a special SMS. The SMS will contain a secret code on receiving which the phone will perform these features and moreover it could send you its current location coordinates.



# SeraphimDroid overview
SeraphimDroid takes a heuristic approach to find out the potentially malicious or harmful application installed on the user’s phone. The heuristics is based on the permission these application uses, but besides that it provides some other security and privacy features as well. All the features that SeraphimDroid provides are:

1. Permission Scanner
2. Call / USSD blocker
3. SMS Interceptor
4. Application Locker
5. Geo-Fencing
6. Remote Lock / Wipe

All these features are helpful to the user, and helps him prevent his phone from harmful application, data theft, and unwanted money loss to premium services and device theft. These services are explained briefly.
Permission Scanner
	
The scanner will go through all the installed application on the user’s device and will scan all the permissions each application uses. Then it will fetch the details about each permission and show the application as red (harmful) or green (safe). There are 4 colour to provide a more varied malware level. The colour level below represents the harmfulness
 
* Green - Safe, uses no dangerous permission.
* Yellow - Could cause trouble but is safe to use.
* Orange - Uses few potentially dangerous permissions
* Red - Most of the permissions used are dangerous.

## Call / USSD Blocker
	
The blocker is built in the application to block outgoing numbers which is not saved in the user contact list but now it has been evolved to provide the blocking control to user. The user could choose to block calls as he wants from the setting. A blacklist is also implemented which will allow user to block only certain numbers on his will.
    
On the other hand the USSD blocker is something kept out of the reach of user but blocks all the dangerous USSD that could be entered. USSDs includes code to factory reset, delete user’s data or lock the phone. The USSD blocker prevent these harmful codes from being executed.
SMS Interceptor
	
SMS Interceptor catches outgoing and incoming messages, scans it and deem the message as being malicious or sent without users notice. Currently, SeraphimDroid only notifies the user about the danger and user have to take action. More advancement will be done in upcoming versions.
Application Locker
	
This could be considered as more of a privacy feature as user will be able to prevent access to certain applications like gallery, people, etc. to others who might access his phone. This will secure others access to user's content and hence is essentially a privacy enhancement.
    
User will have the power to lock any application and unlock it. Whenever a locked application is started a password prompt is shown, on entering the correct password only the locked application can be accessed else the application will be terminated.

## Geo - Fencing
	
Geo - Fencing is something of a new addition to SeraphimDroid. Enabling Geo-fencing create a virtual fence around the device’s current location. If the mobile goes out of the range it starts performing some specific action which users selects while enabling the service. Also, user could enable location updates in case phone got stolen.

## Remote Lock / Wipe
	
If user forgets to turn on the Geo-fencing and phone gets lost this feature can come in handy. This allows user to send a secret code to the user’s device which activates the service. The phone then lock the phone, wipe the user’s data or send the current location of the device or all of at once.

# Implementation details

According to new android navigation guidelines best way to provide navigation in an application is navigation drawer. The drawer uses fragments for each layout that is displayed on the screen. Following the above guideline access to each service is given through the fragments. So like any other application SeraphimDroid starts with a MainActivity.java file which displays the navigation drawers consisting of 6 main fragments, namely,

2. BlockerFragment.java
3. ApplicationLockerFragment.java
4. GeoFencingFragment.java
5. SettingsFragment.java
6. AboutFragment.java

Implementation detail for each fragment is given below.

![UML Diagram](https://raw.githubusercontent.com/nikolamilosevic86/owasp-seraphimdroid/gsoc/Resources/SeraphimdroidUML.png)

## Permission Scanner

Permission scanner scans permission for all the installed application, for that, it need to get the list of all the installed application. PackageManager class provides the required method for that

    List < ApplicationInfo> appList = getActivity().getPackageManager().packageManager.getInstalledApplication(PackageManager.GET_META_DATA);

appList stores the information of all the installed application, then for each item in the list permission are fetched and the details for these permissions are retrieved from the database using a custom class PermissionGetter and weight sum is calculated which is used to determine the danger level for the permission. All this task is performed in a separate thread using class AsyncTask.

ExpandableListView is used to display the installed applications and the child item for each item displays the permissions that is used by that application. With each installed application an indication is displayed to show the danger level for that app and user could uninstall the application by long pressing on the name.
PermissionDescription displays the details about each permission, the threat it poses, what access it provides to the application and how can it be used to damage your data or affect your privacy. It has been themed as a dialog box, because that suits best for displaying some information. 

## Blocker logs
   
 The UI is a tabbed view for showing the logs for each Call, SMS and USSD that could be malicious. The tabbed layout is created using TabHost and ViewPager together in combination to achieve the required navigation flow and good UI design.
	
The broadcast receivers are used to keep check on the malicious activities, for example unaware message sending, premium calls, execution of harmful USSDs etc. These Broadcast receiver includes

1. CallRecepter
2. SMSRecepter

The CallRecepter class is used to intercept incoming and outgoing calls. Every call that is placed by any application is passed through this receiver and then it checks if the called number meets the requirement set by the user i.e. if the number is saved in users contact details or is not present in the user’s blacklist. User could access the preferences regarding call blocker in the settings. Any call not meeting the requirement is logged in the Call logs and is shown in the blocker logs, with the reason for the blocking.

The SMSRecepter class does pretty much the same but with messages. The receiver can only handle received messages, for outgoing messages another service is used because the Android mechanism for outgoing SMSs are different. In case of calls the calls could be blocked or cancelled but for messages its different and specially with outgoing messages. There is no way yet known which could be used to alter the content of outgoing messages, or better block them. The Incoming SMS are deemed malicious and is reported to the user, if the message content contains numbers that are not saved in the contact list of user.

OutgoingSMSRecepter is the class which checks if the outgoing SMS is sent by the user of if the message is sent by some other application. If latter is true a notification is generated giving the application name which sent the message, also the content of the message it sent. More control over SMS can be expected in further development.

## Application Locker

Application locker does just what the title suggests. The locker interface is simple and it displays the list of all the installed application. With each application there is toggle button which lets user to lock or unlock the particular application. The mechanism is simple as is, a database table is created which store the package name of all the locked application and is empty if no application is locked.
        	
The heart and soul of application locker is the background service that keeps track of all the application that is launched. This service is sticky and need to be run always in the background. Android provides API to get the list of recent running task on the device, the AppLockService calls getRunningTasks() method of ActivityManager class object. The list is arrange with the top element being the most recently executed. Using the top most element of the list it is determined whether the application launched is locked or not. If locked the password activity is launched.

The flow chart for the process is shown in the diagram. 
![Application locker](https://raw.githubusercontent.com/nikolamilosevic86/owasp-seraphimdroid/gsoc/Resources/AppLocker.png)
The password activity is implemented as given below.

## Password Activity

The password prompt is implemented using a separate activity and is displayed each SeraphimDroid is started or a locked app is started. The password is stored in the database in the form of byte array, which is actually the SHA256 hashed passcode string. Java provides the required method to hash the string
    MessageDigest digest = MessageDigest.getInstance("SHA-256");
    hash = digest.digest(passwordConfirm.getBytes("UTF-8"));  
hash is then stored in the Database.

Whenever the user enters the password it is validated by getting the byte array from the database and comparing it with the string hash of the passcode entered by the user. If they match password is confirmed and access is granted.

## Geo-Fencing
	
Geo-fencing is the most resource intensive service, it requires you to provide Device Administrator Privilege to the application, which controls the device lock, and wiping of data. Moreover, it asks you to enable GPS for better location tracking, so GPS is must too. Once these features are enabled only then you could access the feature of this service to the full extent.

The class that does most of the work is GPSTracker class, this class gets the current device location from the GPS or network provider whichever is available. Using the location from this class the GeoFencing service keeps track of the device, if it is still inside the virtual fence or moved out of it. The center is set to the location at the time the user starts the service, which acts the center of the fence. After the service is started the location is queried every 10 seconds. Thats not too much battery draining but also not losing the timely location tracking thats needed.

The other important class is GeoFencingService, this class takes care of all the actions that device must perform in case the device is assumed stolen.The device is said to be out of the range by calculating the distance from the center which is the location coordinates used at the time service was started and the current device location coordinates. The API provides the method to do so which is Location1.distanceTo(Location2). This class keeps track of the device location and incase the device is found to be out of the fence, it checks the location  3 more times and when it confirms the phone is out of the fence, it activates the alarming sound using AlarmManager.Similarly, current location is sent to a secure number set by user enables the feature. 

As this service requires a working GPS, a prompt is made if GPS is unavailable and unless user enables the GPS the service is inaccessible. A secure number is required to enable the service to get location and Device Administrator privilege is also must.

## Remote Lock / Wipe
        	
The Geo-fencing requires user to enable the service first but if the user forgets to enable the service he could still lock or wipe data of his phone using remote wipe. Remote wipe uses the same locking mechanism of DevicePolicyManager. It uses the same broadcast receiver created for received SMSs. The receiver checks the message for the secret code set by the user, if the message contains the secret code, it activates the remote services and locks the device and if enabled wipes the user data from the device.
The main methods responsible for performing the remote actions are:

    devicePolicyManager.wipeData (0);
    devicePolicyManager.lockNow ();

For sending current location, current location is fetched using GPSTracker, and using SMSManager API a SMS is sent to the secure number that user believes could be reached in case the user’s device is stolen. The secret code is stored in application preferences which is retrieved each time is a new message is received to check if the message contains the secret code.
