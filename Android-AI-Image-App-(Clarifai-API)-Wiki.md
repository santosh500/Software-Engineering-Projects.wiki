<h1>Background</h1>
<br>
<p>The task was to create an application that takes in a photo using the Gallery and using the API, Clarifai, to obtain a word that best defines the photo. Clarifai uses artificial intelligence to identify the photo and give top concepts that relate to that photo. In the application, that term/concpet is then used to determine the nearest shopping/grocery store that contains that item.</p>
<br>
<p>I used Clarifai, I obtained a key and implemented it in my Clarifai Client for android (the resources are shown below). I then decided to use the Gallery to access my photos, I used online resources to assist me on that (references are shown below and in code). The photo is then displayed in the main page. The photo is then converted from a bitmap to a byte array which will then used by Clarifai to obtain the top tracked word, which is also known as the concept. Next, I used the SuperMarket API. I signed up for a 3-week use for free instead of the main plan, which costs $1299/year. This API was easy to use, I just had to execute the method URLs as strings, and then I would obtain an XML object. I then had to convert the XML object into JSON (code and references are given below). I executed most of my Java code using AsyncTasks, which are asynchronous. I would have to say that although I was successful at implementing SuperMarket API, the API had a number of drawbacks. The main one was that it didn't have a wide array of super markets or grocery stores in their database. For example, there was only one store in the state of Kansas, which was in Lawrence. That is shown by viewing the XML by executing the URL: <a href="http://www.supermarketapi.com/api.asmx/CitiesByState?APIKEY=APIKEY&SelectedState=KS">http://www.supermarketapi.com/api.asmx/CitiesByState?APIKEY=APIKEY&SelectedState=KS</a> <p>The way my search worked was that it obtained items that contained the concept/term in it. As a result, the term "pizza" could find all the items that are associated with it. That includes Pizza rolls, which arent' really pizza. But regardless, the SuperMarket API worked successfully in delivering the results efficiently.</p>
<p><b>The URLs executed in Demo</b></p>
<br>
<a href="http://www.supermarketapi.com/api.asmx/StoresByCityState?APIKEY=024ee6d49f&SelectedCity=Lawrence&SelectedState=KS">Exact URL Execution Location (City: Lawrence, State: KS)</a> 
<br>
<a href="http://www.supermarketapi.com/api.asmx/SearchForItem?APIKEY=024ee6d49f&StoreId=cc130b33bb&ItemName=pizza">Exact URL Execution Item Information(StoreId: cc130b33bb, Item: pizza (from the photo in Gallery))</a> 
<br>

<br>
<h1>Demo</h1>
<br>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-AI-Image_Application/Documentation/images/mainPage1.jpeg" height="800" width="400"/>
<p><b>Main Page A: </b>This shows how the main page looks like for Lab 5. The user has to press "Choose Photo" to access the Gallery of the Phone. From there there the user selects a photo that is either downloaded or taken with the camera.</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-AI-Image_Application/Documentation/images/mainPage2.jpeg" height="800" width="400"/>
<p><b>Gallery Part A: </b>This shows that the user can access the Android Phone Gallery and select photos.</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-AI-Image_Application/Documentation/images/mainPage3.PNG" height="160" width="400" />
<p><b>Gallery Part B: </b>As can be seen here, the user can select a photo from the Gallery. In this situation, I will select the photo of the pizza.</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-AI-Image_Application/Documentation/images/mainPage4.jpeg" height="800" width="400"/>
<p><b>Main Page B: </b>As can be seen, the user can now view the image that was selected as well as show the word that was taken from Clarifai. The concept that was retrieved for this item was "pizza". It displays that under the phrase: "Search Word: ". The user will then click on the button "Search Item" to go to next activity.</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-AI-Image_Application/Documentation/images/mainPage5.jpeg" height="800" width="400"/>
<p><b>Location Page A: </b>This shows the default location of the Location Page. The user is supposed to enter a City and State of the location of their choice.</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-AI-Image_Application/Documentation/images/mainPage6.jpeg" height="800" width="400"/>
<p><b>Location Page B: </b>In this example the user posts the city and state. In this example it was "Lawrence" and "KS".</p>
<img src="https://github.com/santosh500/Software-Engineering-Projects/blob/master/Android-AI-Image_Application/Documentation/images/mainPage67.jpeg" height="800" width="400"/>
<p><b>Result Page A: </b>The result displays the store which is "HyVee Food & Drug" and the address, which is "3504 Clinton Parkway". It also shows the item, descriptions, category (the category or genre the item relates to), and the aisle (which is where the item is located in at the store).</p>

<h1>Links</h1>
<a href="https://github.com/santosh500/Software-Engineering-Projects/tree/master/Android-AI-Image_Application/Source">Source Code</a><br>
<a href="https://github.com/santosh500/Software-Engineering-Projects/tree/master/Android-AI-Image_Application/Documentation/images">Images</a><br>
<a href="https://github.com/santosh500/Software-Engineering-Projects/tree/master/Android-AI-Image_Application/Documentation/Wireframes">Wireframes</a>
<br>
<h1>Resources And References</h1>

How to access gallery from Phone: https://stackoverflow.com/questions/11144783/how-to-access-an-image-from-the-phones-photo-gallery
<br>
Get API Key for Clarifai: https://clarifai.com/developer/account/keys (Located in Code for Client)
<br>
Clarifai Resource and Code: https://www.clarifai.com/developer/quick-start/
<br>
Clarifai Concept Code for Retrieval: http://www.javatraineronline.com/java/image-recognition-in-java-using-clarifai-api/
<br>
Bitmap conversion for photo: https://stackoverflow.com/questions/11144783/how-to-access-an-image-from-the-phones-photo-gallery 
<br>
Clairifai Server Code: https://stackoverflow.com/questions/45596497/i-need-to-send-an-image-file-to-clarifai-server-for-image-classification-but-i
<br>
Bitmap to String: https://stackoverflow.com/questions/13562429/how-many-ways-to-convert-bitmap-to-string-and-vice-versa
<br>
Bitmap to ByteArray: https://stackoverflow.com/questions/4989182/converting-java-bitmap-to-byte-array 
<br>
Bitmap to ByteArray 2: https://stackoverflow.com/questions/4837110/how-to-convert-a-base64-string-into-a-bitmap-image-to-show-it-in-a-imageview 
<br>

SuperMarket API: http://www.supermarketapi.com/Methods_v1.aspx code and API Used
<br>
Exact URL Execution (Stores): http://www.supermarketapi.com/api.asmx/SearchForItem?APIKEY=024ee6d49f&StoreId=cc130b33bb&ItemName=pizza
<br>
Exact URL Execution (Location):http://www.supermarketapi.com/api.asmx/StoresByCityState?APIKEY=024ee6d49f&SelectedCity=Lawrence&SelectedState=KS
<br>

JSONParsing for XML
<br>
http://en.proft.me/2013/12/5/how-parse-json-java/
<br>
https://stackoverflow.com/questions/4308554/simplest-way-to-read-json-from-a-url-in-java
<br>
http://theoryapp.com/parse-json-in-java/
<br>
https://stackoverflow.com/questions/7467568/parsing-json-from-url
<br>
https://stackoverflow.com/questions/3812091/parsing-external-xml-to-json-in-java
<br>
https://www.tutorialspoint.com/java_xml/java_dom_parse_document.htm (How to add the json for XML)
<br>
https://stackoverflow.com/questions/1823264/quickest-way-to-convert-xml-to-json-in-java
<br>
https://stackoverflow.com/questions/32624166/how-to-get-json-array-within-json-object
<br>
https://stackoverflow.com/questions/7467568/parsing-json-from-url
<br>
Delay for AsyncTask Processing
<br>
https://stackoverflow.com/questions/24104313/how-to-delay-in-java