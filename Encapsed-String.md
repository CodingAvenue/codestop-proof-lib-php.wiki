# Encapsed String

Encapsed string are string literals that are included on a variable interpolation. 

```php
$name = "Jerome";

echo "My name is $name";
```

The encapsed string from the code above is `My name is `. Finding that node only needs you to do

```php
$encapsed = $nodes->find('encapsedstring');
```

`$encapsed` will then be a `Nodes` class of encapsed string. To get the string literal, just do `$encapsed->text()` and it should give you the `My name is ` string.