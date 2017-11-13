# Data Types

## String

Using the `text()` method of the `Nodes` class can be sometimes not useful to your use case. This is because the `text()` method will join all string literals on the nodes, including string literals that are on a variable interpolation.

Suppose your looking for the string literal "Hi There" on this php code
```php
$name = "Foo";
$hi = "Hi There";
$greet "$hi $name";
```

Using `text()` in there would give you "FooHi There" which isn't what your looking at. So to find the "Hi There" string literal node. Note, the `value` attr is optional.
```php
$stringNodes = $node->find('datatype[name="string", value="Hi There"]');
```

Calling `text()` on the `$stringNodes` will give you the "Hi There" text.

In the future, we would support regexp on the value attr to make the searching more flexible.

Strings in php can be specified in 4 ways, `single quoted`, `double quoted`, `heredoc syntax`, and `nowdoc syntax`. If you want to specifically find a string literal that is `single quoted`, simply add a `type="single"` attribute.

```php
$stringNodes = $node->find('datatype[name="string", value="Hi There", type="single"]');
```

`$stringNodes` will be an empty nodes since all of the strings where using `double quoted` strings. To get the `double quoted` pass `double` to the type attribute. `heredoc` and `nowdoc` will also be the value of the type attribute if you wish to find a string constructed using the `heredoc syntax` or `nowdoc syntax` respectively

## Arrays

Given the following code

```php
$nameArray = array('foo', 'bar', 'baz');
echo $nameArray[2]; // Display 'baz'
```
To find the array construction node

```php
$arrayNodes = $nodes->find('datatype[name="array"]');
```
`$arrayNodes` will be a `Nodes` class instance of the `array('foo', 'bar', 'baz')` node.

If you wish to explicitly want to return associative/indexed array nodes pass an addition `type` attribute on the search `$nodes->find('datatype[name="array", type="associative"]');` will return all associative array nodes. Pass `indexed` if you wish to return all indexed arrays.

To get array key/index fetching like on the echo statement

```php
$arrayFetchNodes = $nodes->find('datatype[name="arrayfetch"]');
```

`$arrayFetchNodes` will be a `Nodes` class instance of the array fetch. You can add an attribute `variable` to `arrayfetch` to return only array fetch nodes of a particular variable, e.g. `$nodes->find('datatype[name="arrayfetch", variable="nameArray"]')`