# Important Links and information:
Email:cvgq6b@mail.umkc.edu

Wiki link for ICP:https://github.com/canismajor88/web-and-mobile-programming-/wiki/ICP-Four

Video link for ICP:https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=0e0200ec-4c26-4c55-8084-ada70175cc15
# ICP Task One To-Do list:
I was pretty stuck on task one of this ICP and started researching how to accomplish it. In the research process, I ran across a series of articles on Developer Mozilla. The articles were a tutorial on creating a to-do list app in Angular from scratch. I followed the steps laid out in the set of articles and built my app, but as a result, most of the code I had gotten from the articles. The article's content had taught me a great deal about many concepts in Angular, such as: including one component within another, multiple types of decorators, the way how the code behind interacts with the template, *ngIf, *ngFor , deployment of apps, and many more concepts. I just wanted to confirm if it was ok that I did this.

## Images of Code:

### HTML for task one app component:

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP5/TaskOne/HTMLTaskOneItemComp.PNG?raw=true)

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP5/TaskOne/HtmlOneAppCompoent.PNG?raw=true)

this code shows my list of item component and all the associated input elements in the html. I used directives such as *ngif and *ngfor to manipulate the elements on the page. I also used property binding and event binding to pass data between the template and the type script. 

### TS for task one app component:

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP5/TaskOne/TSForAppComp.PNG?raw=true)

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP5/TaskOne/TsTwoForAppComp.PNG?raw=true)


This is where all my event handling and overall logic takes place for my app component. I created a list of object type item and a filter for those items. I also created the logic to add and remove items in here.
### Item interface:

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP5/TaskOne/Item.PNG?raw=true)

Ts for item
### Html for item component:

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP5/TaskOne/HTMLTaskOneItemComp.PNG?raw=true)



This is the template for the item component. I use *ngif directive to handle the log for different actions that be run on an item. The component correctly adjusts its self to the actions the user takes such as editing completing. 
### TS for item component:

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP5/TaskOne/ItemCompTs.PNG?raw=true)

I have to code to allow for communication between components and the code for editing an item.

## Output for task one:

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP5/TaskOne/TodoList.PNG?raw=true)

My Todo List

# ICP Task Two Countdown timer list:
This task taught me about event binding and subscribing to an event to continuously update the form. I also used another coding tutorial to help me with this one.

### HTML for task two app component:

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP5/TaskTwo/HTMLTaskTwo.PNG?raw=true)

This is where I set up the elements to be bound in the TS.

### TS for task two app:

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP5/TaskTwo/TStaskTwoPartOne.PNG?raw=true)

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP5/TaskTwo/TSTaskTwoPartTwo.PNG?raw=true)

I used subscribe to continuously update the time in the front end code, and converted the date to an accurate amount time for each unit.

### Output for task two:

![](https://github.com/canismajor88/web-and-mobile-programming-/blob/main/ICP5/TaskTwo/Capture.PNG?raw=true)

# References:
To-Do List: https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Client-side_JavaScript_frameworks/Angular_todo_list_beginning
Count down timer:https://javascript.plainenglish.io/implement-a-countdown-timer-with-rxjs-in-angular-3852f21a4ea0

 

