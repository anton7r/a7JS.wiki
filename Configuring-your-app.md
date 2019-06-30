# Configuring your app

The app configuration file (config.js) is for configuring the router

There is also other configuration that you can do.

## Routes

First you wanna care about routes and pages.
Pages are basically different screens on your single page applications flow.

Using a slash ("/") at the start of route is important.

If there is a star ("/*") it will match every request. 

If the router is given a path ("/users/user-1").

It will try match it equally if it didn't find the equal value. 

Then it will try ("/users/*") If there's no match.

Then it will ("/*") If there isn't a match either then it will give a error in the console. 

**Routes value should always be one of the pages name!**

## Then page titles
the default_title should not matter that much because if that value is not set then it will use the DOM's title as the default.

in titles you match routes to then set titles.

## Modules
 
Modules are smaller html components than pages that should be used if you have repeated html code.

### How to access and use Modules? 

There are Two ways to do this 

you can add a data-a7-render-module="modulename" data attribute to the element that you want to fill with the modules content with and then use a7.renderModules() to render it or multiple modules at once.

Or

you can get and set the module by using a7.module("modulename").get() or a7.module("modulename").set("New Content")

# Now you're set!
When you want to ship the site go look at 
[Transforming the project to production](https://github.com/anton7r/a7JS/wiki/To-production)