# a7.routes
It's the router of a7JS and it is in it self pretty self explanatory.
Essentially it takes a route / path / URL inside your app. And when it routes to a given url it will show the page that you attached to it.

## The * (Star) Symbol
It is used to match URL where the starting bit until to the `*` is the same and anything after it. For example
`/users/*` would be matched with `/users/bob` and `/users/bob/likes`

## Syntax
```javascript

a7.routes({
    "[route]": [component]()
})
```
## Examples
```javascript
/* index.js */
import a7 from "a7js";
import homePage from "./components/homePage";

a7.routes({
    "/home": homePage()
})

```