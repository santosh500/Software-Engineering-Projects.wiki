<h1>Background</h1>
<p>This project deals with creating a Food Search Application. Therefore, the user inputs a food and a location and the results will yield the top 5 Google search terms related to the food. The results will also yield the top 5 places to find that food in the location given. This also deals with analyzing and performing unit testing, which is vital for validating application accuracy. The mashup implemented the Ionic Framework. This framework is unique for Hybrid app development. As a result, it allows for the development to be produced for Web and Mobile. For the demo images it shows the results in both views.</p><br>
<p>It was assigned to create a mashup that consisted of two web services, with one of them being a knowledge service. As a result, it was decided to use the knowledge service Google Knowledge Graph Search API. It was also decided to use the API called Foursquare, which was the service of choice. Foursquare to give search results for the top 5 locations of food. This was done using various options. This was decided because it was given that it could be any web service that was not the same as the two used in the previous project. Therefore, it couldn't be YouTube Data API or Google Translate API. As a result, Foursquare was chosen. Foursquare is an API that is used to query location information which is great for searching. Google Knowledge Graph Search API is used to query results and show the top trending searches or the most popular searches. The way the mashup works is that there is a home page, the user then clicks on a button that takes the user to the modal application. The modal then allows the user to input a location and a food. The user will then see the results of the top 5 Google search terms, that are given from Knowledge Graph Search API, as well as displaying the top 5 food locations, which is given from the Foursquare application.</p><br>
<p>This Foursquare application code was based on previous Tutorial source code, but it was modified for this application and written to accommodate the purposes of this mashup (see Resources & References). The Google Knowledge Graph Search API had certain features that were obtained from their Documentation on the website. That code was modified and adapted to suit this mashup's purpose. As for the Ionic project, it was based off of one of the todoApp that was given in the Tutorial 6 Source code. The code was stripped and used as a template to build the core of my application from scratch. Plugins, hooks, and platforms were from the source code, but they were not used in my mashup. It was used more as a template. I referenced this in the Resources & References section.</p> <br>
<h1>Demo</h1>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Web-Ionic-API_Application/Documentation/img/web1.png"/>
<p><b>Web Home Page A: </b>This shows how the basis of the Food Search Application looks like for the Home Page. The user clicks on the button "Click to Enter Food App" to enter the mashup application. </p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Web-Ionic-API_Application/Documentation/img/web2.png"/>
<p><b>Web Mashup Page A: </b>This shows how the Mashup Application shows up as. It comes up as a modal. on the screen. It has great interactive features and looks. As can be seen, the user can input a food and location in the "Please Enter a food" and "Please Enter a location" fields. There is a button to display the results. That is "Display Food Results".</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Web-Ionic-API_Application/Documentation/img/web3.png"/>
<p><b>Web Mashup Page B: </b>This shows how the results of the Mashup Application. It shows the Google search results from Knowledge Graph Search API under "Top Google Search". The top food locations by Foursquare API are shown under "Top Food Locations".</p>


<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Web-Ionic-API_Application/Documentation/img/android1.png"/>
<p><b>Android Home Page A: </b>This shows how the basis of the Food Search Application looks like for the Home Page. This shows the top part before scrolling down.</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Web-Ionic-API_Application/Documentation/img/android3.png"/>
<p><b>Android Home Page B: </b>This shows what happens when scrolled down. The user clicks on the button "Click to Enter Food App" to enter the mashup application. </p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Web-Ionic-API_Application/Documentation/img/android4.png"/>
<p><b>Android Mashup Page A: </b>This shows how the Mashup Application shows up as. It comes up as a page rather than a modal, like in the Web version. It has great interactive features and looks. As can be seen, the user can input a food and location in the "Please Enter a food" and "Please Enter a location" fields. There is a button to display the results. That is "Display Food Results".</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Web-Ionic-API_Application/Documentation/img/android5.png"/>
<p><b>Android Mashup Page B: </b>This shows how the results of the Mashup Application. It shows the Google search results from Knowledge Graph Search API under "Top Google Search". The top food locations by Foursquare API are shown under "Top Food Locations".</p>
<h1>Unit Testing</h1>
<p>Unit testing is important to software development. As a result, Unit tests were created to test the app. The unit tests were composed using Karma as a config test suite via a NodeJS command line, and applying the Jasmine framework to write the tests. The tests in the code are located <a href="https://github.com/santosh500/CS5551_PaulCharles_labassignments/blob/master/Lab6/Source/mainApp/www/tests/unit_tests.js">here</a>.
The tests include: <br>
* <b>Test 1</b> Verify if length of a loop ends: This was relevant to my mashup, because it makes sure that the loops I had in my code were accurate.<br>
* <b>Test 2</b> Verify if String is Same as URL: This was relevant to my mashup since I took in a lot of URLs from web services for Foursquare and Knowledge Graph to get my results.<br>
* <b>Test 3</b> Validate that Google Search and Foursquare gives 5 values: This was relevant to my mashup, because it makes sure that I am getting the right number of results from the web service to display for Foursquare and Knowledge Graph API.<br>
* <b>Test 4</b> Validate Google and Foursquare Strings: This was relevant to my mashup since I took in strings and make sure that the first two tests were validated. This was a fourth test to validate Test 2 and Test 3.<br><br>
<h3>Images for Tests</h3><br>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Web-Ionic-API_Application/Documentation/img/UnitTests/unitTests1.PNG"/><br>
<p><b>Karma Test Configuration and Setup: </b>This shows how the NodeJS command line when I created the Karma config file and setting it up.</p><br>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Web-Ionic-API_Application/Documentation/img/UnitTests/unitTests2.PNG"/><br>
<p><b>Karma/Jasmine Test Results: </b>This shows the results of the unit tests. As can be seen, all four passed successfully.</p><br>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Web-Ionic-API_Application/Documentation/img/UnitTests/unitTests3.PNG"/><br>
<p><b>Karma Chrome Result: </b>This shows that Chrome gets activated and displayed when running the tests.</p><br>

<p>As a result, all four of the tests passed successfully.</p><br>

<h1>Links</h1>
<a href="https://github.com/santosh500/Software-Engineering-Projects/tree/master/Web-Ionic-API_Application/Source/mainApp">Source Code</a><br>
<a href="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Web-Ionic-API_Application/Source/mainApp/www/tests/unit_tests.js">Unit Test Suite Code</a><br>
<a href="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Web-Ionic-API_Application/README.txt">Resources & References (README)</a><br>

<h1>Resources & References</h1>
<p><b>FourSquare Credentials</b> <a href="https://foursquare.com/developers/app/Z2TN2KU0NO0KFPAQT4AXV1UHCAT4YTPGITT2TFDJQMRGCOOQ">https://foursquare.com/developers/app/Z2TN2KU0NO0KFPAQT4AXV1UHCAT4YTPGITT2TFDJQMRGCOOQ</a> </p>
<p><b>Ionic API Reference</b> <a href="http://ionicframework.com/docs/v1/components/#header">http://ionicframework.com/docs/v1/components/#header</a> </p>
<p><b>Google Knowledge Graph API Search (Used and referenced in Code)</b><a href="https://developers.google.com/knowledge-graph/">https://developers.google.com/knowledge-graph/</a></p>
<p><b>CS5551 Tutorial 3 Source Code (Used and referenced for the foursquare application, but used for specific purpose, see code reference for more details)</b> CS5551 Tutorial 3 Source Code: CS5551_T3-WebMashUp-Part1\CS5551_T3-WebMashUp\MashUp\app\app.js (no URL/website resource)</p>
<p><b>CS5551 Tutorial 6 Source Code (Used and referenced as a template and was stripped and built for my mashup application see code reference for more details)</b> CS5551 Tutorial 3 Source Code: CS5551_Tutorial6_SourceCode\CS5551_Tutorial6_SourceCode\todoApp (no URL/website resource)</p>
<p><b>Jasmine Framework Reference</b> <a href="https://jasmine.github.io/1.3/introduction.html">https://jasmine.github.io/1.3/introduction.html</a> </p>
