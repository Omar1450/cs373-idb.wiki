## Front-end Development

The front-end utilized multiple different technologies to create the structure and look of the page. We used Bootstrap to make sure that the design was simple but also responsive and worked well with mobile and tablet devices. And AngularJS was used for the logic and connection between data elements in the Javascript file and their representation in the HTML page. Angular allowed for easy use of the Model View Controller concept.

Splash Page

The navigation bar at the top of the page was created with a standard Bootstrap class. It is portrayed to display the major pages horizontally on a large device, but collapses on smaller ones. In mobile, the page buttons are condensed into a list which is toggled by a hamburger button on the right side of the navigation bar. The bar is also set to a fixed position so the user can access it quickly regardless of their position on the page.

The splash page has larger elements to show the basic modules of the website: Champions, Summoners, and Teams. Each module has a picture and a button leading to the page listing their elements. Each of the pictures was given a white border in an attempt to make them look more distinctive against the background.

## About Page

The about page is made up mainly of wells and list groups from Bootstrap classes. The team member profiles are constructed within wells, which contain a picture of the member, their name, a short bio, and information about their role in the project.

Followed by the profiles are various lists, depicting the statistics, data sources, and multitude of tools that were created or utilized for the project. These elements use list group classes from Bootstrap to easily and responsively portray a list of elements. And for list items that are links to other sites are completely clickable buttons. Also, some elements which portray numerical information have a small gray badge to show the number of that specific property of the project.

## Table Pages

Each table page has an identical design: after a title and a description of the following information, is a search bar and a table. Both of these have basic designs which utilize Bootstrap classes and also Font Awesome icons. Their logic was made and implemented with AngularJS. The search bar is connected to a variable that is then passed to an Angular filter, which limits the results of the table by the search term entered in the bar. Angular was also used to allow sorting of the table by allowing the user to click on any table head element. Clicking on that element again would switch between ascending and descending sorting order. Using a class from Bootstrap, the table itself was made to be responsive, by switching to a horizontal scrolling mode in mobile devices.

## Champion/Summoner/Team Pages

The pages for each individual element of the data are simply wells of corresponding data. For summoners and champions, and icon also goes along with the information. Elements which have lists utilize Angular to iterate through the list structure of the data in Javascript and create multiple HTML elements for each index of the list. These parts are contained within nested wells inside the larger data well.

Elements of the data that are connected together are linked through hyperlinks in the data wells. If a certain champion is in the Top 3 Champions of a specific summoner, then the link for that summoner will appear on the summoner’s page. This is similarly the case for summoners who are members of a team. This is achieved through AngularJS. The data for Top 3 Champions and summoners on a team are stored as ID’s of that champion or summoner. So, we created a function in Javascript that would take the ID as an argument and search through the corresponding data set for the right champion or summoner. If they are not listed in the data, the function returns an invalid value. But if they are, the index of the element in the array of data is returned by the function. This index is then used to print the name of the element on the page instead of the ID, and to link that name to the actual page of the element.


## API Design

The API design is mostly focused on getting info about individual instances from the models (champions, summoners, teams). We also included URLS to get all of the data from the models as well as a full text search over everything.

### Querying for all instances

URLS are provided for each model to get a list of all instances. For example to get all champions, an API user can call.

http://dudecarry.me/api/champions/

This might return too much data at once, especially as the data grows as we scrape. So, in the next few iterations we will probably need to add query parameters to support pagination and sorting. For now we’ve left it because the data is small enough to load all at once.

All three models support this query:

Champions: /api/champions
Summoners: /api/summoners
Teams: /api/teams

### Querying for single instances

For each model we decided to create multiple ways of querying for a single instance. For example, to lookup a single champion an API user can use this URL:

http://dudecarry.me/api/champion/<id>

And to query by name an API user can use this URL:

http://dudecarry.me/api/champion/by_name/<name>

Some models support more options, like teams, which can also be queried by tag name:

Here is the full list of options for querying for individual instances of models.

Champion: (by id, by name)
Summoner: (by id, by name)
Team: (by id, by name, by tag)

 The actual URLS and documentation for all of these are available from the apiary API (http://docs.dudecarryme.apiary.io/)


### Full text search

Full text search covers all the data from each models, and may be used to make a search bar over the full website.

Each model has different fields that are searchable:


Champion searchable fields: id, name, title.
Summoner searchable fields: id, name, rank, mastery score
Team searchable fields: id, name, tag, rank, status

This will probably be implemented just with an already existing module for SQLAlchemy such as SQLAlchemy-FullText-Search, or directly with MySQl queries if necessary.


## Scraping API

We scraped data from https://developer.riotgames.com/ web API.
This website provides a full API reference which we used to get the champion, summoner, and team data. We also used the Python modules, requests and json in order to scrape the data and then format it into dictionaries

Getting the champion data was a little easier than getting the summoner and team data. We wrote a Python script to scrape data from the Riot web API. For Champion data, we used 

r = requests.get(
https://global.api.pvp.net/api/lol/static-data/na/v1.2/champion?api_key=a5b55989-0be8-452f-bc45-2c5265ce99c3) 

Champ_data = json.loads(r.text)

json.loads() receives a json object and returns a Python data structure which contains the data we need. In this case, json.loads() returned with a dictionary containing Champion data. With this dictionary we then used it to access the champion names, ids, titles, and other attributes.  
We used the same procedure as above of 

requests.get(url_containing_variable)
json.loads(response.text) 

for the Summoner and Team data. We initially got a list of Summoner names from a third party website, na.op.gg, we then made the script read in the list of names from a file called “summoner_names.txt” and made requests to the API to get the summoner ID for each corresponding summoner name.  We stored the summoner name and the respective ID into a dictionary called players as (summoner_name : summoner_id) pairs. We then traversed this dictionary using a for loop and made requests for summoner data for each summoner_id in the dictionary. The summoner data also contained the teams that the summoner was in. We recorded the team data into a dictionary called team_data, where it stored various attributes relevant to the Team model. We also stored the team data for each of the teams that the summoner was in to the summoner data set, a dictionary called player_data. The data models can be reviewed in the Model Section of the wiki.