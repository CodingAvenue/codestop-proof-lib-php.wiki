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