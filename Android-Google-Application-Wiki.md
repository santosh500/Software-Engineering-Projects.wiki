<h1>Android Google Application </h1>



<p>I created an application that contained two major components. The first component was a Register/Login feature. The second component was primarily an application using the Google Places and Google Maps, which was from the  https://developers.google.com/. This website was located in the spreadsheet as one of the APIs that can be selected to use in this feature of the lab. As a result, it was decided to use a combination of both Google Maps API and Google Places, which were two API's contained in Google Developers.</p>

<p>In terms of Login, the user can register using four fields. The Username and Password fields are then taken to the login page using the Intent and StartActivity feature of Android. After these fields are taken they are used to validate if the user did the login correctly with the right credentials. This was all executed using Java code, for determining the login was successfull. If the login failed, it will display a failed login message. The OAuth 2.0 sign-in used was Google. As a result, the user can login using their Google Account. This feature was implented successfully, and it is noted in the images.</p>

<p>As for the application, the user can enter a location using the Google Places API, this contains an autocomplete feature. The user can then select the right option and confirm the location. The location details are then displayed in a separate activity. This was an activity I designed fully, and I used the API functions to execute this in Java. After that, the user can then view the location on a map using features from the Google Maps API.
<br>

<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-Google_Application/Documentation/images/RegisterPage.PNG" />
<p><b>Register Page A: </b>This shows the register page and the fields associated with it. This includes First Name, Last Name, Username, Password.</p>

<br>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-Google_Application/Documentation/images/RegisterPage2.PNG" />
<p><b>Register Page B: </b>This shows the register page when it is filled with actual fields. The Username is "santosh500" and the Password is "paulsantosh". That is important for Login.</p>
<br>

<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-Google_Application/Documentation/images/LoginPage1.PNG" />
<p><b>Login Page A: </b>This shows when the wrong credentials are entered. As can be seen, a Toast comes up that shows "Login Failed". This is because I entered "santosh50".</p>
<br>

<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-Google_Application/Documentation/images/GoogleSignIn2.PNG" />
<p><b>Google Sign-In A: </b>This shows what happens when you click on the "Sign In with Google" button. The OAuth 2.0 is verified and it gives the user the ability to login with User.</p>
<br>

<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-Google_Application/Documentation/images/GoogleSignIn.PNG" />
<p><b>Google Sign-In B: </b>This shows that the user can login with a previously login account. In this situation I am able to login with my Gmail: santosh41690@gmail.com. Therefore it shows that the Google Sign In works efficiently. </p>
<br>


<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-Google_Application/Documentation/images/GoogleApplication1.PNG" />
<p><b>Application Page A: </b>Upon successfull Login, it navigates the user to the Application page. This was created using the API's Google Places and Google Maps API Business/Google Maps API from the developers.google website.</p>

<br>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-Google_Application/Documentation/images/GoogleApplication2.PNG" />
<p><b>Application Page B: </b>The user can enter a location using the Google Places API, this image demonstrates the autocomplete feature associated with it because when the user types "UMKC" it shows the several options including "University of Missour-Kansas City".</p>
<br>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-Google_Application/Documentation/images/GoogleApplication3.PNG" />
<p><b>Application Page C: </b>The user can then select the place as confirmation, as can be seen in this image. This is done using Google Places API.</p>
<br>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-Google_Application/Documentation/images/GoogleApplication4.PNG" />
<p><b>Application Page D: </b>After the user confims the location, the location details will show up. This includes the name, address, and phone number. It also gives an option to view the location on the map.</p>
<br>

<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-Google_Application/Documentation/images/GoogleApplication5.PNG" />
<p><b>Application Page E: </b>The map displays the location, as can be seen in the image. This page also gives the option to go back to the original application page, with the button: "Back to Search".</p>

<h1>Links</h1>
<a href="https://github.com/santosh500/Software-Engineering-Projects/tree/master/Android-Google_Application/Source">Source Code</a><br>
<a href="https://github.com/santosh500/Software-Engineering-Projects/tree/master/Android-Google_Application/Documentation/images">Images</a><br>
<a href="https://github.com/santosh500/Software-Engineering-Projects/tree/master/Android-Google_Application/Documentation/WireFrames">Wireframes</a>
<br>


<br>
<h3>References and Resources (references can also be found in README.txt file in Lab 4 [https://github.com/santosh500/CS5551_PaulCharles_labassignments/tree/master/Lab4]) </h3>
<p><b>Setting Up Google Auth Sign In</b></p>
<p>Package Name: https://stackoverflow.com/questions/8075162/what-should-be-the-package-name-of-android-app</p>
<p>Video on Setup and SHA-1 Field: https://www.youtube.com/watch?v=usGfUfbF01s</p>
<p>Google Sign In Configuration: https://developers.google.com/identity/sign-in/android/start-integrating</p>
<p>Google Developers Sign In Code for : <a>https://developers.google.com/identity/sign-in/android/sign-in (reference also seen in code [MainActivity.java])</a></p>
<p>Google Developers Sign In Code for (GitHub Resource): <a>https://github.com/googlesamples/google-services/blob/master/android/signin/app/src/main/java/com/google/samples/quickstart/signin/SignInActivity.java#L51-L55 (reference also seen in code [MainActivity.java])</a></p>
<p>Google Developers Sign Out Code for : <a>https://developers.google.com/identity/sign-in/android/sign-in </a>(reference also seen in code [MainActivity.java])</p>

<p><b>Google Places And Maps References:<b></p>
<p>Google Places Getting Started: <a>https://developers.google.com/places/android-api/start</p>
<p>Google Places Signup and API Keys: <a>https://developers.google.com/places/android-api/signup</a></p>
<p>Google Places Placepicker <a>//Code was derived and referenced from Google Developers: https://developers.google.com/places/android-api/placepicker</a>(reference also seen in code [PlacesApp.java])</p>
<p>Google Map API and Key: <a>https://developers.google.com/maps/documentation/android-api/</a>
<p>Location of Parcelable: https://stackoverflow.com/questions/37183184/passing-lat-lng-to-another-activity-in-android</p>
<p>Charsequence translate: https://stackoverflow.com/questions/7707556/how-to-convert-charsequence-to-string-in-java/7707563</p>


<p><b>**Code is located in: https://github.com/santosh500/CS5551_PaulCharles_labassignments/tree/master/Lab4/Source</b></p>
