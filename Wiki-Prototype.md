MVP:
 
User will be able to use Google Sign-in to login and create their own personal account. In their account, they will have options to create groups ,find groups to study with using google maps, and log out.The create groups option should allow users create a new group by filling in inputs for course, start and end time, specify number of people, and choose a location among three buttons, which will be then be displayed on the map. The find friends using google maps button should generate a map with all groups currently studying. Log out should allow users to log out of their g-mail accounts. 

  During the Beta Release stage, we are modifying parts of the app, which include changing structure of the Create Groups Page, where we are adding a pop up menu to pick location, and cleaning up our code.

Add on features:

Markers will be filtered. A new app icon will be created. Add a splash page before the google sign-in. Users can add their friends or other users who they meet through the app.

Beta Release Roles:
 
Adam: Markers generated will be generated on Map, testing.

Melissa: Updating the GitHub Wiki for On-Boarding, Updating the team contract, testing.

Daniel: Landing Page, YouTube video.

Amy: Adding a pop up menu to the Create Groups option page.

--------------------------------------------------------------------------------------------------------------------------

**On-Boarding For new Studiquest developers:**

Studiquest is an app to help students find other students to study with on UB's North campus using Google Maps. 
Our goal is for students to build friendships, attain better understanding of concepts using collaborative learning, and have them engage with people, where under normal circumstances, would not likely meet them in big lecture halls.  

This App uses Android studio as our front end and Firebase as our backend. 

Tasks: (Amy's task is recommended to get done first) 

Task 1(Daniel's): Program a button to remove a user's course in the SelectCourses class. The User's course should be removed from their course list in the database.

Task 2(Melissa's): Add a Time Picker widget to replace the "start time" and "end time" text input boxes in the CreateGroups class. When times are picked, the times should be stored in the database when the "Create Group" button is pressed.

Task 3(Adam): Filter the Google Maps markers to show only the courses a user is taking (displayed in the Select Courses) in the GoogleMaps class.  

Task 4(Amy): Fix the names of courses to Abbreviations (ex. CSE instead of computer science) in the SelectCourse class and their strings values, also create a Splash Screen before our google sign in page.
