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

## Finding function parameters if passed by reference

To check if a given function parameters is expecting a reference just add `paramsByRefs` attribute with a comma separated values of parameters name that you expect to be a reference. E.g. `$funcNode = $nodes->find('function[name="foo", paramsByRefs="param1, param2"]');`  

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