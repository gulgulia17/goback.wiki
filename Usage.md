To use the helper provided by this package, Just follow the steps below.
The helper takes the following Parameters:

Parameter | Default | Description
--------|-------------|-------------
`boolean` | `true` | Used to disable the HTML for the back button, which will only return the URL of the previous page.

Now in your blade file use it like this

```php
  {!! Helper::goBack() !!}
```
this will generate a button using bootstrap classes and in case you don't want to use bootstrap you can pass ``` false ``` as a parameter 

like this ->

```php
  {!! Helper::goBack(false) !!}
```