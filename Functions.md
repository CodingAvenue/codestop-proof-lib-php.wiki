# Functions

## Finding User Defined Functions

Given the following php code
```php
functions foo()
{
   return "bar";
}
```

Finding the `foo()` function node

```php
// $nodes is an instance of a `Nodes` class.
$functionNodes = $nodes->find('function[name="foo"]');
```

`$functionNodes` will then be a `Nodes` class. You can then traverse further to check what is inside the function body.

```php
$returnNodes = $functionNodes->find('construct[name="return"]');
```

`$returnNodes` will then be a `Nodes` class with the return statement node.

## Finding function calls

TODO