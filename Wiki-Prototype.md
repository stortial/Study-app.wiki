MVP:
 
User will be able to use Google Sign-in to login and create their own personal account. In their account, they will have options to create groups ,find groups to study with using google maps, and log out.The create groups option should allow users create a new group by filling in inputs for course, start and end time, specify number of people, and choose a location among three buttons, which will be then be displayed on the map. The find friends using google maps button should generate a map with all groups currently studying. Log out should allow users to log out of their g-mail accounts. 

  During the Beta Release stage, we are modifying parts of the app, which include changing structure of the Create Groups Page, where we are adding a pop up menu to pick location, and cleaning up our code.

Add on features:

Markers will be filtered. A new app icon will be created. Add a splash page before the google sign-in. Users can add their friends or other users who they meet through the app.

Beta Release Roles:
 
Adam: Markers will be generated on Map, testing.

Melissa: Updating the GitHub Wiki for On-Boarding, Updating the team contract, testing.

Daniel: Landing Page, YouTube video.

Amy: Adding a pop up menu to the Create Groups option page.

--------------------------------------------------------------------------------------------------------------------------

**On-Boarding For new Studiquest developers:**

Studiquest is an app to help students find other students to study with on UB's North campus using Google Maps. 
Our goal is for students to build friendships, attain better understanding of concepts using collaborative learning, and have them engage with people, where under normal circumstances, would not likely meet them in big lecture halls.  

This App uses Android studios as our front-end and Firebase as our back-end. 

**Instructions**:
 
1) In Android Studios, go to Tools -> Android -> SDK manager 
SDK Platforms 

Please check/install Android 7.0 (Nougat) and above. 

SDK tools 

Verify the following boxes are checked: 

Android SDK Build-Tools
Android Emulator
Android SDK Platform-Tools
Android SDK Tools
Documentation for Android SDK
Google Play APK Expansion library
Google Play services
Google USB Driver
Google Web Driver
Intel x86 Emulator Accelerator (HAXM installer)
Support repository
    - ConstraintLayout for Android
    - Solver for Constaint Layout
    - Android Support Repository
    - Google Repository 

2) Go to Build -> Clean Project and Rebuild Project.
Running the app: 

1) Locate a box at the top of the toolbar between a hammer icon and a play icon. Verify that it is under 'app'
2) Click the play button to run the app. A 'Select Deployment Target' window should appear. 
3) To run the app using the emulator, please click 'Create New Virtual Device'. Select Nexus 5X and click on 'Next'. Select Nougat with API level 25 and install. Once it is installed, click 'Finish'. 
4) Click on the play button again and this time, the Nexus 5X emulator will show on the list of virtual devices. Click on the device and click 'Ok'. 
5) The project will build and the emulator will appear. It might take quite some time for the emulator to show based on your computer performance so please be patient. 
6) Once the emulator is booted, the app should run automatically. 
7) If a prompt appears stating to update the Google play store, proceed to update it. 
8) In the case where the app does not show, click on the play button again (now with a dot) and it will rebuild and relaunch the app again. 

On Github, create a branch for your task (either task 1, 2, 3, 4)

**Tasks**: (Amy's task is recommended to get done first) 

**Task 1(Daniel's)**: Program a button to remove a user's course in the SelectCourses class. The User's course should be removed from their course list in the database.

1) Make a xml button (In MyClassesActivity.java and myclasses.xml) that would delete a specific course from a course list. The course deleted from the list should also delete a "course" node in the database (Firebase).

**Task 2(Melissa's)**: Add a Time Picker widget to replace the "start time" and "end time" text input boxes in the CreateGroups class. When times are picked, the times should be stored in the database when the "Create Group" button is pressed.

1) In the create_groups.xml remove text boxes with the id's "editText12" for "start time" and "editText2" for end time. Replace these text boxes with buttons.

2) Program the buttons to each link to a new page that contains a time picker. The buttons should be labeled "Start Time" and "End Time".

3) Program the time pickers to select start time in one picker and end time in the other picker. Once times are selected, the times should be added to the database when the Create Groups is clicked.

To test these Time Pickers, we will provide you access to our Firebase account, where you will see the picked times when you create a group in our database of groups.

**Task 3(Adam's):** Filter the Google Maps markers to show only the courses a user is taking (displayed in the Select Courses) in the GoogleMaps class.  



**Task 4(Amy's)**: Fix the names of courses to Abbreviations (ex. CSE instead of computer science) in the SelectCourse class and their strings values, also create a Splash Screen before our google sign in page.

1) Fix all the strings and there names that are related to courses at UB ex: string name ""ANAAnatomicalSciences"" should just be "ANA" as well as the actual string name.
To be clear ANA Anatomical Sciences
SHOULD BE: ANA 
Also make sure all the courses/majors are included by looking at UB's undergrad catalog..
there might be 1 or 2 missing.

2) Then after the string names and string values are all changed, in the select_course.xml layout file there is a bunch of Checkboxs (already created) and would have to make sure that the new string name and values are updated. ex

           <CheckBox
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/ANAAnatomicalSciences"<---- should now be ("@string/ANA) 
       android:id="@+id/check_boxx2"                                     and the value of that string is also ANA
        style="@style/forcheck_box"
        android:onClick="selectedItem"/>

Most apps usually have a screen that appears for around 6 seconds with the app's logo and name(ex: Venmo, Spotify), then disappears and proceeds right to the main page..in our case GoogleSignIn (java)
