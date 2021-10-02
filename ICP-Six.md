# Important Links and information:

Email:cvgq6b@mail.umkc.edu

Git hub link for ICP:https://github.com/UMKC-APL-WebMobileProgramming/ICP6-canismajor88

Video link for ICP:https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=791319d3-4861-4f30-aae6-adb500265bb1

# ICP SIX

In this ICP I learned the concepts of routing, services, and using restful to consume APIs. I learned about observables via subscriber functions on my API calls. I had used an article and a series of videos to help me get off the ground for this ICP. In this App I have 3 custom components that all and routing between all of them. I  know I could have combined the recipe finding functionality with the restaurant finding functionality, but I wanted to practice routing between the pages.

# Images of Code:

## Html Code:

I used bootstrap in my project to give it a better look and feel and had used many of its HTML components in my code.

### Nav Bar

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Components/Html/Navbar.PNG?raw=true)

I have used this same navbar through all of my templates for the 3 components I had created to navigate my web application. This was a handy way to implement routing between my components.

### Carousel

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Components/Html/Carousel.PNG?raw=true)

I used the carousel to occupy the white space left on my templates.

### Input and Card Creation

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Components/Html/InputAndCardCreation.PNG?raw=true)

The Html code between the recipe and restaurant components is pretty similar so I only felt the need to take one code snip. In this code, I take the input from the user and call the FindRecipes event with that input. I then call the API in the TS and create cards for each one of the "Hits" I get from the API.

## TypeScript

### Routing

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Components/Componets.PNG?raw=true)

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Components/TypeScript/Routing.PNG?raw=true)

This is where I set up the routing between my components.

### API Calls

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Components/TypeScript/APICall.PNG?raw=true)

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Components/TypeScript/APICallTwo.PNG?raw=true)

This is where I call my API service in both my components and store the data from them. I learned about observables while building this code. I also feed the user input into my services here. I had to use //@tsignore to index into json. 

### Services

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Services/EdamamAPiService.PNG?raw=true)

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Services/FourSqareApiService.PNG?raw=true)

I called the APIs here and passed them my API keys and query params the returned the result. This actually only a little code for a lot of learning.

### Interfaces 

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Interfaces/Recipes.PNG?raw=true)

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Interfaces/Venues.PNG?raw=true)

This is the shape of the objects I am getting from the json I'm receiving from the APIs. I learned doing this is a lot easier than indexing into the json.

## Output

### Home

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Output/Home.PNG?raw=true)

### Resturant 

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Output/Rest.PNG?raw=true)

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Output/RestSearch.PNG?raw=true)

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Output/ReastFound.PNG?raw=true)

### Recipe

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Output/Recipe.PNG?raw=true)

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Output/RecipeSearch.PNG?raw=true)

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP6/Documention/Output/RecipeFound.PNG?raw=true)

# Refrences:
article: techiediaries.com/angular/angular-8-7-tutorial-example-rest-api-httpclient-get-ngfor/

Video Series: https://www.youtube.com/watch?v=zayeU5AOsHI

