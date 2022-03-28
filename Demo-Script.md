### Introductions (15-20 sec): tell the audience your name & your background! 

Hi everyone, we're the group behind NeighbourboodEats. My name is Albert and I'm here with my teammates Ben and Christian. We are three UBC grads transitioning into software development. 

### Inspiration for the project (30-45 sec): the user story, pitch

For our project, we wanted to build an app that would allow neighbours to buy and sell homecooked food to each other. 
So imagine you move to a new city and you miss your grandmas homecooked meals. You feel like restaurants just arent quite the same. 
Using our interactive map, you can easily find a replacement grandma in your new city selling her own homecooked dishes. ~~that might be just as good or maybe even better than your real grandma's homecooked dishes.~~

### Walk-through of the main features (120-150 sec): tech stack, challenges

*~~Lets say you just moved to NYC and are craving your grandmas homecooked tawainese food.interface allows you to easily find what you're looking for.~~ Using our app, you can search for dishes, sort by different fields such as ..., and filter vendors by their distance away from you~~, which allows you to narrow your search down to a certain radius.~~ Our map allows you to browse and visually see all the different dishes being sold, and each dish's cultural style represented by the country's flag. 
 
Log in as user 3 - make sure buyer mode is on

in demo:
1. search by distance first
1. sort by rating
1. search by Taiwan
1. Select the dish with the highest rating

* I am pretty hungry, so lets add both dishes to the cart. 
* (in the cart)
* Remove a dish
* Pay in cart using stripe demo card info
* go to previous order
* add a review

* Switch to vendor mode
* show the order that was just received
* add a new dish
* show on the map

### Tech Stack
* Our app is built with React, Node, and express / postgres. Our styling was done using the Material UI library. Our app's features were built around the google maps api, which we used to render a map, fetch geocoordinates for addresses, and locate where ever you are in the world. 

### Challenges We Faced
* Google maps api outage
* Planned out our entire project before writing any code, using state management diagrams, ERD's, Route Planning, Wireframing

### TeamWork
* Pair programmed entire project so everyone could learn all aspects of the project

### Further developments (30-60 sec): in the future, we'd like to explore x and y, etc.
* ~~only load options within view window of map~~
* ~~better options for uploading images~~
* ~~more features for user interaction (messages, exact pickup locations etc)~~
* have a backup in place for if the google maps api goes down
