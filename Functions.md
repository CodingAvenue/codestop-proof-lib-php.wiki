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

```php
function display($string)
{
  echo "$string\n";
}

display("Hi There");
```

Given the php code above to get the function call node, you will do

```php
$funcCallNodes = $nodes->find('call[name="display"]');
```

`$funccallNodes` will be an instance of `Nodes` class for the node that represent the `display("Hi There");` line.