<p>In this lab I created two applications. In the first application I created a login page in which I use the Google Sign-In API. In the second application I created a mashup that contained the option to type a word and translate it using the Google Translation API. This mashup also showed the top-trending YouTube video when clicking a button. This was done using the YouTube Data API v3.</p>
<br>
<p>Since API's were used throughout the Lab, a lot of code was reused from other online resources. These locations of the code is shown in the source code and referenced towards the bottom of the Lab Report, as well as the README (Resources and References).</p>
<br>
<h1>Login Application</h1>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Google-YouTube_Application/Documentation/images/loginPage1.png"/>
<p><b>Login Application A.</b> This displays the base of how the Login Application looks. Since the lab instructions said to choose one of the "Social Networking Services", it was decided to use Google Developers Sign-In API. </p> 

<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Google-YouTube_Application/Documentation/images/loginPage2.png"/>
<p><b>Login Application B.</b> This shows when the user clicks on the Google Sign-In button under the title "Sign in with Google". As can be seen the automatic login shows up.</p> 

<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Google-YouTube_Application/Documentation/images/loginPage3.png"/>
<p><b>Login Application C.</b> This shows the next pop-up window for the password from Login Application B.</p> 

<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Google-YouTube_Application/Documentation/images/loginPage4.png"/>
<p><b>Login Application D.</b> This shows the Google Sign In button when the user is logged in. As can be seen, it says "Signed In"</p> 

<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Google-YouTube_Application/Documentation/images/loginPage5.png"/>
<p><b>Login Application E.</b> This shows the Google Sign In button after the user clicks the "Sign Out Google" button. As can be seen it signed the user out and displays "Sign In".</p> 

<p><b>OAuth 2.0 Information for Login Application</b></p>
<p>Client ID: 783979252228-c297ftf5so4h0s7q1qgn452ga5407tu5.apps.googleusercontent.com</p>
<p>Client Secret: K52criAJ2USHlxVBwmXmAe9k (didn't use in the code)</p>
<p>Redirected URI: http://localhost663342 (my localhost on my computer)</p>
<br>
<h1>Mashup Application</h1>
<p>For the Mashup Application, I created a single page that contained an input box for the user to enter a word. I then showed a part where the word is being outputed. </p>
<br>
<p>I then click on the dropdown and that translated the word based on what language was chosen. The code for this was taken from a resource online. That is shown below in the Resources and References list. This code did not require a Google Translate API key from the Google Developers Console. If that was to be used, it would be billed for $300/year. As a result, it was decided to use the Google API Translate Page feature and use tags to change a word. The base of this code was from the resource was given from W3 Schools (see Resources and References). <b>Also, all three languages that were specified in the lab instructions (Spanish, Hindi, Arabic, as well as many others) were displayed in the drop down, and can be translated. Therefore this satisfies the bonus requirement.</b></p>
<br>
<p>For the YouTube Data feature, I created a button to display the top trending video based on view count. The same word the user inputs in the input box, which was translated can also trigger the top trended video. That was the assumption from the instructions. There was source code used in this was from an online resource. Those references are located below and in the code I wrote. In the used source code, there was a reference to display this. That code was only used for it's functions to display the video. I utilized that in my mashupPage.html page. It was assumed that "top-trending" was a sign of highest view count.Therefore view count was used as the parameter.  A YouTube Data API key was obtained from the Google Developers console.</p>
<br>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Google-YouTube_Application/Documentation/images/mashup1.png"/>
<p><b>Mashup Application A.</b> This shows the Mashup application look. As can be seen, it contains a UI interface for a word, a dropdown for language choice, and a button for YouTube searches.</p> 
<br>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Google-YouTube_Application/Documentation/images/mashup2.png"/>
<p><b>Mashup Application B.</b> This shows how a user can enter a word or sentence in the box. In this example, the word "car" is used.</p> 

<br>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Google-YouTube_Application/Documentation/images/translate1.png"/>
<p><b>Translation Application A.</b> This shows how a user can select several choices of languages from the Google Translate API.</p> 
<br>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Google-YouTube_Application/Documentation/images/translate2.png"/>
<p><b>Translation Application B.</b> This shows when the user translates the word, which is tranlated car to "coche" from English to Spanish.</p> 
<br>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Google-YouTube_Application/Documentation/images/youtube1.png"/>
<p><b>YouTube Application A.</b> This shows what happens when the user clicks the "Search YouTube" button. As a result, it displays the top trending video. The result shown is verified when searching the "view count" filter on YouTube.</p> 
<br>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Google-YouTube_Application/Documentation/images/youtube2.png"/>
<p><b>YouTube Application B.</b> This shows the highest viewed video on YouTube for the word "car". This was filtered by "View count". As can be seen, this is the same video that displayed from my mashup application. Therefore, this shows my YouTube feature worked correctly.</p> 
<br>
<p><b>Bonus Parts</b></p>
<p>Arabic translation of "car"</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Google-YouTube_Application/Documentation/images/bonus_arabic.png"/>
<br>
<p>Hindi translation of "car"</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Google-YouTube_Application/Documentation/images/bonus_hindi.png"/>


<p><b>Credentials (API Key) for YouTube Mashup Application</b></p>
<p>API Key: AIzaSyAI_byjzhHQ3cXcpe70aXDjNVNgl1CCe-k</p>
<p>**API was enabled in settings on Google Developers Console</p>
<br>

<p><b>WireFrames</b></p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Google-YouTube_Application/Documentation/images/WireFrames/Mashup%20Wire%20Frame.png"/>
<br>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Google-YouTube_Application/Documentation/images/WireFrames/WireFrame%20Login%20Page.png"/>
<br>
<p><b>References and Resources (references can also be found in README.txt file in Lab 3 [https://github.com/santosh500/CS5551_PaulCharles_labassignments/tree/master/Lab3]) </b></p>
<p>Google Developers Console: Received the Login key, ID, secret, and URI setup https://console.developers.google.com/apis/</p>
<p>Google Developers Sign In Code for : <a>https://developers.google.com/identity/sign-in/web/ (reference also seen in code [loginPage.html])</a></p>
<p>Google Developers Sign Out Code for : <a>https://developers.google.com/identity/sign-in/web/sign-in#get_profile_information </a>(reference also seen in code [loginPage.html])</p>
<p>Google Translate API Code Reference (W3 Schools) : <a>https://www.w3schools.com/howto/howto_google_translate.asp</a>(reference also seen in code [mashupPage.html])</p>
<p>YouTube Data API Source Code (parts of this code was used in my assignment, a reference is made in my source code): <a>https://github.com/FriesFlorian/ViralVideos</a>(reference also seen in code [item.html/app.js])</p>
<p>YouTube Data API Video Reference(referenced from the previous reference): <a>https://www.youtube.com/watch?v=-vH2eZAM30s</a>(reference also seen in code [item.html/app.js])</p>
<p>Bootstrap References (Alert): <a>https://www.w3schools.com/jsref/met_win_alert.asp</a>
<p>Bootstrap References (Input Type): <a>https://www.w3schools.com/bootstrap/bootstrap_forms_inputs.asp, https://www.w3schools.com/bootstrap/tryit.asp?filename=trybs_input_height&stacked=h, http://jsfiddle.net/MeycD/</a>
<p>Bootstrap References (CSS-border and radius): <a>https://www.w3schools.com/cssref/css3_pr_border-radius.asp</a>
<p>YouTube Image (Copyright by Google and YouTube) **This is not my image (I used it to make my page look better): <a>https://stackoverflow.com/questions/41142914/possible-to-remove-center-middle-red-youtube-play-button-form-iframe-embedded</a>

<p><b>**Code is located in: https://github.com/santosh500/CS5551_PaulCharles_labassignments/tree/master/Lab3/Source</b></p>
