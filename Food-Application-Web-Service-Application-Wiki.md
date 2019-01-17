<h1>Background</h1>
<p>This deals with using the Node Express framework to create a private REST service, which is a Mashup of at least two public REST services. The first web service was Edamam, which is a Nutrition API and a useful web service.
 The second API chosen was Google Knowledge Graph Search API, which is a knowledge service. Since the goal was to produce a private REST API service, the overall application looks very simple because the goal was to show that the service is good enough to yield results for both services. As a result, the REST API that I produced gives the JSON information to the user for any food type. The JSON information that is given from Edamam is the label as well as the five top ingredients (measures) associated with the food. The JSON information from Google Knowledge Graph Service API yields the name, type, description, detailed description, and result score (a rating for how many online search results from Google). As a result, it shows a lot of information that can be useful in any API for food and general search. For our project (Team 2), it can be used to allow for the user to search for items and food and obtain results. That will help for the group/event feature of our project. It was also private and ran on my 8010 port in my localhost. </p> <br> <p>For this project, I used an online template from a video series I watched on Node JS in YouTube. I used that template to develop my private REST service, so the templated code is referenced and utilized and based off that template. But the logic, design, and implementation code is originally mine. I also used some code from the tutorial source code for this project. See the References and Resources as well as Source Code. </p><br>
<h1>Demo</h1>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Food-Application-Web-Service_Application/Documentation/img/base.png"/>
<p><b>UI Page: </b>This shows the interface that the user will utilize to input data. Since the goal of this lab was to create an API, the UI was simple because the goal of it is to show results.</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Food-Application-Web-Service_Application/Documentation/img/pizzaWord.png"/>
<p><b>Example 1 Input: </b>This shows the user putting the value "pizza" to obtain API results.</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Food-Application-Web-Service_Application/Documentation/img/pizzaJSON.png"/>
<p><b>Example 1 Results: </b>This shows the JSON output from the API for the value "pizza".</p>

<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Food-Application-Web-Service_Application/Documentation/img/appleWord.png"/>
<p><b>Example 2 Input: </b>This shows the user putting the value "apple" to obtain API results.</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Food-Application-Web-Service_Application/Documentation/img/appleJSON.png"/>
<p><b>Example 2 Results: </b>This shows the JSON output from the API for the value "apple". As can be seen, the Google Knowledge Search API results gave the results for Apple, the technology company, rather than apple as in food.</p>
<h3>Extra Images</h3>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Food-Application-Web-Service_Application/Documentation/img/edamamJSON.PNG"/>
<p><b>Edamam JSON Result Comparision: </b>This shows the JSON output for Edamam from Example 1 (pizza) is the same. As a the information from my API. As a result this shows accuracy for the value "pizza". </p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Food-Application-Web-Service_Application/Documentation/img/googleJSON.PNG"/>
<p><b>Google Knowledge Graph JSON Result Comparision: </b>This shows the JSON output for Knowledge Graph from Example 1 (pizza) is the same as the information from my API. As a result this shows accuracy for the value "pizza". </p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Food-Application-Web-Service_Application/Documentation/img/localhost.PNG"/>
<p><b>Localhost Private Server: </b>This shows how my API works privately. It calls the localhost and port 8010 to execute it. </p>






<h1>Links</h1>
<a href="https://github.com/santosh500/Software-Engineering-Projects/tree/master/Food-Application-Web-Service_Application/Source/Lab8">Source Code</a><br>
<a href="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Food-Application-Web-Service_Application/README.txt">Resources & References (README)</a><br>
<a href="https://github.com/santosh500/Software-Engineering-Projects/tree/master/Food-Application-Web-Service_Application/Documentation/img">Images</a><br>

<h1>Resources & References</h1>
<p><b>Node.js Basics</b> <a href="https://www.youtube.com/playlist?list=PL55RiY5tL51oGJorjEgl6NVeDbx_fO5jR">https://www.youtube.com/playlist?list=PL55RiY5tL51oGJorjEgl6NVeDbx_fO5jR</a>
(Main video for the template and code that was used and implemented for the lab assignment)</p>
<p><b>nodejs-basics-tutorial</b> <a href="https://github.com/mschwarzmueller/nodejs-basics-tutorial/tree/master/07-get-post">https://github.com/mschwarzmueller/nodejs-basics-tutorial/tree/master/07-get-post</a> (Main GitHub for the template and code that was used and implemented for the lab assignment)</p>
<p><b>CS5551 Tutorial 8 Source Code (Used and referenced as a template and was stripped and built for my API private REST service see code reference for more details)</b></p>
<p><b>JavaScript Features</b> <a href="https://www.youtube.com/playlist?list=PL55RiY5tL51oGJorjEgl6NVeDbx_fO5jR">https://www.youtube.com/playlist?list=PL55RiY5tL51oGJorjEgl6NVeDbx_fO5jR</a> </p>
<p><b>W3 Schools</b> <a href="https://www.w3schools.com/js/">https://www.w3schools.com/js/</a> </p>

