# a7.page
It is a faster way to access elements that are inside the `[data-a7-page-container]` because we cache the page container in memory.

## Accessing elements
`a7.page.find()` takes the element as the first parameter with css like syntax.

`a7.page.find()` will not return anything if you havent declared a method.

## Methods

`a7.page.find().get()` will return the element.

`a7.page.find().html()` will return elements html if the `.html(parameter)` is not set 

If the parameter is set then it will set the html content as the parameters value.

`a7.page.find().text()` works the same as the .html() method!