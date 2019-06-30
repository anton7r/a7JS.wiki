# Menus
Add `data-a7-menu="menuname"` to the menu so a7.js can take care of the menu states for you!

You can also add `data-a7-default-state="[open|closed]"`

By default it is `closed` but if you want it to be open then do so.

## Menu states
When the menu is open it has the `class` `.a7-menu-(menuname)-open`

And when it is closed it has the `class` `.a7-menu-(menuname)-closed`

## Menu toggles

## Closing the menu on rout
By default it is turned off.

If you want to close the menu on rout add the following code to your app
```javascript
a7.closeMenuOnRout(menuname);
```
