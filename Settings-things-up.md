# a7JS setup
so you are new to a7JS and want to get started with it?

no worries our Documentation is gonna help you get started

first of all make sure you have a `page container` in the `index.html` like this:
```html
<div data-a7-page-container></div>
``` 
it's gonna be the place where `a7.render()` will render your elements.
And since a7JS is mainly an spa framework it comes with an router we recommend you only serving the index.html like you would with an single page app.


and in your javascript file you want to have it something like this:
```javascript
var app = a7.app
//optionally you can shorten a7.createElement to el
var el = a7.createElement

app.routes = {
    //The "/*" means that its gonna route to that if it cant find anything more relevant to the requested material
    "/*" : "mainPage"
}

app.pages = {
    mainPage: {
        onRoute: a7.render(
                el("div", {class:"mainDiv"}, "Welcome to the default screen of my app!")
        )
    }
}
//a7.init() will initialize a7JS. Without it most of the features of a7 wont work.
a7.init()
```