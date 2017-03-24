# Cooking Time


## Carol Huang, Kyle Dalal, Masahiro Ward, Aldo Carranza, Yiran Shen

---
# Introduction

In today's society, it is next to impossible for a hungry person to choose the perfect meal to satisfy the craving. There are countless options of cuisines, dishes, and ingredients that could go together to satisfy the primal urge of hunger. In order to make the decision-making process easier, our team envisioned a website that could be used as a shining beacon of light through the dense, confusing fog of cooking.

Focusing on 3 different cuisines, our website outlines several different recipes composed of a plethora of ingredients. To the aspiring chef, these three pillars will provide multiple recipes based on what the cook has in their pantry. For instance, rice is used throughout many cultures in many dishes; our rice page will link to all recipes containing this ingredient. 

The pillars of our website are: 
* Cuisine
* Recipe
* Ingredient 

## Cuisine 

In order to capture a diverse array of foods, our website features different foods from around the globe. We wanted a diverse palate of tastes for the aspiring chef to sample. In the future, the website can be enhanced by adding more types of cuisine from more exotic locations. 

* Japanese cuisine focuses on bringing out the most savory flavors from the various ingredients.  With a focus on harmonizing the various ingredients of the seasons, Japanese cooking reminds one of a quiet life on a small farm or a fishing village.  Sushi being the most famous Japanese dish, our team determined that this would be the best recipe to start our website.
* Indian cuisine focuses on the harmony of spices.  Many dishes from this large country rely on various masalas, or spice mixes, to bring out the flavor of their ingredients.  The hot climate of India has influenced the recipes here to become extremely spicy, and foreigners eating these dishes should beware of the tongue-burning effects that these meals can have.
* French cuisine is the modern haute cuisine - literally “high cooking”, and with good reason.  Many French foods focus on the meticulous preparation of ingredients and careful presentation of the completed foods.  These dishes are characterized by their focus on exotic ingredients such as tongue and caviar, and were initially designed so that only the rich could eat them.  Recently, modern techniques and instruments have made haute cuisine available to most people, and our webpage supports this trend of accessibility by providing these delicious recipes to all.

For each cuisine, there are several attributes that are listed in order to give further insight into the differences and similarities.

## Recipes

Recipes are what define a cuisine and the uniqueness associated with it. A chef can choose from 3 basic recipes, with many more expansion opportunities in the future. 

* Indian curry is a standard staple dish from India. Its highly distinctive yellow color comes from the copious amounts of turmeric added to this delicious dish. Chickpeas provide the base flavor for the curry and the fluffy white rice provides the distinctive pleasing texture of the dish on the palette. 
* Sushi is by far the most famous Japanese dish that has propagated throughout the world so much it has become a seeming symbol of Japanese cuisine. Consisting of raw fish known as neta placed rice, sushi is an exotic concept that was born due to Japan’s special climate and its abundance of various fish.
* Lemon Butter Scallops combine the tastes of sourness of lemons with the fullness of butter into the golden fried deliciousness of scallops. Add some pasta and you have perfection. The distinctive aroma of garlic perfectly complements the exotic character of the scallops. It is truly the epitome of French cuisine where greatness is standard.

The ingredients are as follows: 
* Turmeric
* White Rice
* Wine

The following image illustrates the flow diagram of our website. It is created using the three pillars mentioned above, and provides various instances of each pillar.  Additionally, the attributes for each pillar were designed in such a way to provide easy access to the other two pillars.  For example, the Curry page will connect to both the Indian Cuisine and Turmeric pages, and provide links to the Cuisine and Ingredients pages separately.  This provides an easy way for the user to navigate throughout the pages, if he/she does not with to use the navigation bar.


## Use cases
Aspiring chefs require guidance on their journey into the culinary arts. Our website aims to serve everyone: from Gordon Ramsey to a clueless high-schooler, our website maintains a clean and direct user interface which allows the exploration of the art of cooking. 

For example, someone may be browsing the website looking for a recipe in the Japanese cuisine. That person may want to cook sushi, and click on the link to find the recipe. In the recipe, there are links to the ingredient rice. Once clicked, information about that ingredient would appear -- things such as calorie count, price, and even an additional reference. If there was another recipe that featured white rice, then there would a be a link to that recipe as well. 

This feature is especially helpful for the chef who enjoys buying in bulk but also enjoys variety. Using the ingredients page, a chef can browse all recipes that contain a specific ingredient, in the chance that they want to make something else. 

# Hosting
## Namecheap
A domain name, "cookingti.me" was purchased for use in our usage in this project. Under the Advanced DNS settings, 2 "A Records" were created, with the host as "@" and the IP Address as 192.30.252.153 and 192.30.252.154, respectively. Finally, a CNAME Record was created pointing to Masahiroward.github.io.

## Github
Our website was setup via GitHub Pages. A repository called "cs329e-idb" was created, wherein the "Github Pages" setting was clicked. In the repository, a CNAME document was created that contained the domain name that was purchased from Namecheap, "cookingti.me". 

The CNAME, or canonical name, allows for the aliasing of "cs329e-idb" repository from the Namecheap Domain. The Namecheap domain name has a CNAME profile that points to the "cs329e-idb" repository, which has a matching CNAME document with the redirected website's name. 


# Web design
The splash page was designed to display a home menu and provide easy navigation to our users. The navigation bar was created and included in every page to facilitate smooth browsing throughout the website. A Javascript script was included to add a fade in/fade out feature when navigating between the Cuisine, Recipes and Ingredients model pages. In further work, we could extend this functionality throughout the site. The script was created using Node.js and history.js packages. Every time you switch between the model pages, the table in the current page fades out and loads the table in the clicked/loaded page. The design of each page was created by Carol Huang and applied throughout the website.


