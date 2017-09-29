<h1>Background</h1>
<br>
<p>In Lab 5, the task was to create an application that takes in a photo using the Gallery and using the API Clarifai to obtain a word that best defines the photo. Clarifai uses artificial intelligence to identify the photo and give top conccepts that relate to that photo. In the application, that term is then used to determine the nearest shopping/grocery store that contains that item.</p>
<br>
<p>For this lab, I used Claifai, I obtained a key and implemented it in my Client for android (the resources are shown below). I then decided to use the Gallery to access my photos, I used online resources to assist me on that (references are shown below and in code). The photo is then displayed in the main page. The photo is then converted from a bitmap to a byte array which will then used by Clarifai to obtain the top tracked word, which is also known as the concept. In the next phase of the Lab, I used the SuperMarket API. I signed up for a 3-week use for free instead of the main plan, which costs $1299/year. This API was easy to use, I just had to execute the method URLs as strings, and then I would obtain an XML object. I then had to convert the XML object into JSON (code and references are given below). I executed most of my Java code using AsyncTasks, which are asynchronous. I would have to say that although I was successful at implementing SuperMarket API, the API had a number of drawbacks. The main one was that it didn't have a wide array of Super Markets in their database. For example, there was only one store in the state of Kansas, which was in Lawrence. That is shown by viewing the XML by executing the URL: <a href="http://www.supermarketapi.com/api.asmx/CitiesByState?APIKEY=APIKEY&SelectedState=KS">http://www.supermarketapi.com/api.asmx/CitiesByState?APIKEY=APIKEY&SelectedState=KS</a>
</p>
<br>
<br>
<h1>Demo</h1>
<br>
<img src="https://github.com/santosh500/LabPrivate/blob/master/Images/mainPage1.jpeg" height="800" width="400"/>
<p><b>Main Page A: </b>This shows how the main page looks like for Lab 5. The user has to press "Choose Photo" to access the Gallery of the Phone. From there there the user selects a photo that is either downloaded or taken with the camera.</p>
<img src="https://github.com/santosh500/LabPrivate/blob/master/Images/mainPage2.jpeg" height="800" width="400"/>
<p><b>Gallery Part A: </b>This shows that the user can access the Android Phone Gallery and select photos.</p>
<img src="https://github.com/santosh500/LabPrivate/blob/master/Images/mainPage3.PNG" height="160" width="400" />
<p><b>Gallery Part B: </b>As can be seen here, the user can select a photo from the Gallery. In this situation, I will select the photo of the pizza.</p>
<img src="https://github.com/santosh500/LabPrivate/blob/master/Images/mainPage4.jpeg" height="800" width="400"/>
<p><b>Main Page B: </b>As can be seen, the user can now view the image that was selected as well show the word that was taken from Clarifai. The concept that was retrieved for this item was "pizza". It displays that under the phrase: "Search Word: ". The user will then click on the button "Search Item" to go to next activity.</p>
<img src="https://github.com/santosh500/LabPrivate/blob/master/Images/mainPage5.jpeg" height="800" width="400"/>
<p><b>Location Page A: </b>This shows the default location of the Location Page. The user is supposed to enter a City and State of the location of their choice.</p>
<img src="https://github.com/santosh500/LabPrivate/blob/master/Images/mainPage6.jpeg" height="800" width="400"/>
<p><b>Location Page B: </b>In this example the user posts the city and state of "Lawrence" and "KS".</p>
<img src="https://github.com/santosh500/LabPrivate/blob/master/Images/mainPage67.jpeg" height="800" width="400"/>
<p><b>Result Page A: </b>The result displays the store which is "HyVee Food & Drug" and the address which is "3504 Clinton Parkway". It also shows the item, descriptions, category (the category or genre the item relates to), and the aisle (which is where the item is located in at the store).</p>

<h1>Resources And References</h1>
<p>