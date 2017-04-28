# Variables

## Finding Variables

Given the following code

```php
$name = "Jerome";

```

Finding the variable node will be

```php
// Assuming that $nodes is an instance of the Nodes class

$variable = $nodes->find('variable[name="name"]');
```

`$variable` would then be a `Nodes` class of variable `name`.

A bit of a warning, since variables can appear on almost every part of the code, like a variable can used on an assignment operations or could be used on an expression. Finding variable might then give you more result than you normally expected. It would then be better to first find the expression/construct/operators where you expect the variable will be used, then further traverse the result to find the variable node.

Function and method parameter variables are not included on the results. This is primarily because, functions and methods parameters are represented as a `Param` instance of the PHP Parser and not as a `Variable`. So they won't be seen when we traverse for variables.

```php
function joinMe($string1, $string2)
{
   return $string1 . $string2;
}
```

On the code above, finding for variable `$string1` would only give you the variable node inside the function body. The parameters on the function won't be included on the result.
## Variable Interpolation

Given the following code

```php
$name = "Foo";

$greet = "Hi $name!";
```

To get the variable interpolation node
```php
$interpolateNodes = $nodes->find('interpolation');
```

`$interpolateNodes` will be an instance of the `Nodes` class. To get the string part of the interpolation, just do `$interpolateNodes->text()`