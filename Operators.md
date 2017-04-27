# Operators

Check the [PHP Manual](http://php.net/manual/en/language.operators.php) page for the list of operators.

## Assignment Operator

To find the assignment operator node
```php
// Given the following php code

$first = "First Name";
$last = "Last Name";

// $node is an instance of the Node class
$assignment = $node->find('operator[name="assignment"]');
```

`$assignment` will be a `Nodes` instance with two node on it, since the assignment operator was used twice. If you want to specifically find an assignment operator that is assigned to a particular variable name you only need to do this.

```php
$assignment = $node->find('operator[name="assignment", variable="last"]');
```

`$assignment` will now be a `Nodes` instance with only one node on it and that is second assignment operator since it's the one that assigns it to the `$last` variable.

Since `$assignment` is also an instance of the `Nodes` class, you can call the `text()` method to get the literal string of the assignment. In this case the returned value is a `Last Name` string.

## String Operators

### Concatenation operator

To find string concatenation nodes
```php
// Given the following code
$name = "Foo " . "Bar";

// $nodes is an instance of the Nodes class
$concatNode = $nodes->find('operator[name="concat"]');
```
`$concatNode` will be a `Nodes` instance of the concatenation of `Foo ` and `Bar` strings. Calling `text()` method on the `$concatNode` will result to `Foo Bar` string.

### Assignment Concatenation operator

To find assignment concatenation operator
```php
// Given the following code
$name = "Foo ";
$name .= "bar";

// $nodes is an instance of the Nodes class
$assignConcat = $nodes->find('operator[name="assign-concat"]');
```

`$assignConcat` will be a `Nodes` instance of the assignment concatenation operator. You could also find assignment concatenation operator that is assigned to a particular variable. You only need to add additional attribute on the operator selector.

```php
// Given the following code
$foo = "foo";
$bar = "bar";
$foo .= " baz";
$bar .= " baz";

$assignConcat = $nodes->find('operator[name="assign-concat", variable="bar"]');
```

`$assignConcat` will then be a `Nodes` instance of the assignment concatenation operator that uses the `$bar` variable.