<h1>Background</h1>
<br>
<p>The task was to modify the application from previously and implement a Cordova plugin from: <a href="http://ngcordova.com/docs/plugins/">http://ngcordova.com/docs/plugins/</a> The plugin that was decided to be used was <a href="http://ngcordova.com/docs/plugins/dialogs/">Dialogs</a></p> The way in which the dialog plugin was implemented was by creating a prompt when the application opens, and allowing for the user to input their name. Then their name title will be displayed on the screen in the format: "Hello " + name. The second task was to implement and analyze the performance of the application and HTML pages. This was done by using the plugin YSlow. This plugin was downloaded and was run on the browser. This yielded results that included Gradle, Components, and Statistics. YSlow is utilized for each HTML page. Since my application was one HTML page and a modal, it was only utilized for the one HTML page. The third task was to transfer the application to a mobile device. This was done by obtaining the apk from the output folder after the application is built from Cordova. This apk file is then transferred to the device and installed. Images of this is shown below in the Demo. Overall, these tasks were not too difficult to complete or implement. To verify that my app is installed on my device, it is noted in the Demo below by image: "Image Deployed on Device".
<br>
<p></p>
<h1>Demo</h1>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Mobile-Ionic-API_Application/Documentation/img/Image1.jpeg" height="700" width="360"/>
<p><b>Android Device Prompt A: </b>This shows the prompt that says "Enter Your name". As a result, the user will input their name.</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Mobile-Ionic-API_Application/Documentation/img/nameFill.jpeg" height="700" width="360"/>
<p><b>Android Device Prompt B: </b>This shows the user inputting a value for their name. As a result the user put the name "Paul Charles".</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Mobile-Ionic-API_Application/Documentation/img/FinalResult.jpeg" height="700" width="360"/>
<p><b>Android Device Display: </b>This shows the result from the prompt. As a result, it displays "Hello Paul Charles".</p>
<br>

<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Mobile-Ionic-API_Application/Documentation/img/web1.png" />
<p><b>Web Device Prompt: </b>This shows the prompt that says "Enter Your name". The user then inputs "Paul Charles".</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Mobile-Ionic-API_Application/Documentation/img/web2.png" />
<p><b>Web Device Display: </b>This shows the result from the prompt on the web. As a result, it displays "Hello Paul Charles".</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Mobile-Ionic-API_Application/Documentation/img/web3.png" />
<p><b>YSlow Result A: </b>This shows the Grade Results for YSlow. This shows that this application has a grade of C, which means it can use some improvement.</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Mobile-Ionic-API_Application/Documentation/img/web4.png" />
<p><b>YSlow Result B: </b>This shows the Components Results for YSlow. This displays the types of documents, images, and files associated with YSlow.</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Mobile-Ionic-API_Application/Documentation/img/web5.png" />
<p><b>YSlow Result C: </b>This shows the Statistics Results for YSlow. This displays the total weight of the HTTP Requests. As can be seen, a lot of it is being utilized from JavaScript.</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Mobile-Ionic-API_Application/Documentation/img/imageDeployed.jpeg" height="800" width="400"/>
<p><b>Image Deployed on Device: </b>This shows that the image was successfully deployed on my Android Device. It shows by the Ionic application icon: CS551_Lab7.</p>
<br>
<h1>Links</h1>
<a href="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Mobile-Ionic-API_Application/Source">Source Code</a><br>
<a href="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Mobile-Ionic-API_Application/Documentation/img">Images</a><br>

<h1>Resources And References</h1>
<p>Code and practices were derived from these resources.</p>
<br>
Installing Dialog and other Features: <a href="https://www.tutorialspoint.com/cordova/cordova_dialogs.htm">https://www.tutorialspoint.com/cordova/cordova_dialogs.htm</a>
<br>
Cordova Plugins and Code Used: <a href="http://ngcordova.com/docs/plugins/dialogs/">http://ngcordova.com/docs/plugins/dialogs/</a>
<br>
Prompt code: <a href="https://www.w3schools.com/jsref/met_win_prompt.asp">https://www.w3schools.com/jsref/met_win_prompt.asp</a>
<br>
