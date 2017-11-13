# Operators

Check the [PHP Manual](http://php.net/manual/en/language.operators.php) page for the list of operators.

An operator search requires a `name` attribute, which is the name of the operator you are trying to find. Additional attribute may be included on some operators to refine the search.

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

## Assignment Ref Operator

To get an assignment nodes that is using the reference syntax use the `assign-ref` operator name. E.g. `$nodes->find('operator[name="assign-ref"]');`. You can all pass an additional `variable` attribute which will filter the result to that variable. Another attribute can be pass `variable-ref` which will be use to filter which variable it is referencing to.

## Increment Operators

To find an increment operator node

```php
// Given the following code

$var = 1;
$var++;
++$var;

$increment = $node->find('operator[name="increment"]');
```
`$increment` will be a `Nodes` instance with two nodes on it, since the increment operator was used twice. To only find a `post` or `pre` increment operator, pass a `type` attribute on the selector:

```php
$node->find('operator[name="increment", type="post"]');
```

This will return a single node which is only the post increment node. Pass `pre` on the `type` value to get the pre increment node.

You can filter the result more by specifying the variable name that was used on the operator `$node->find('operator[name="increment", variable="var"]')`. This will return only increment operator used on a `var` variable.

## Decrement Operators

Finding the `decrement` operator is the same with the `increment` operator, only change the operator name from `increment` to `decrement`. 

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

## Arithmetic Operators

To find an arithmetic operator nodes just add the operator name on the name attr.

```php
$add = 1 + 1;
$sub = 2 - 1;
$mul = 1 * 3;
$div = 2 * 2;
$mod = 4 % 2;
$pow = 4 ** 2;

// Finding the additional operator
$nodes->find('operator[name="addition"]');

// Finding the additional operator
$nodes->find('operator[name="addition"]');

// Finding the subtraction operator
$nodes->find('operator[name="subtraction"]');

// Finding the multiplication operator
$nodes->find('operator[name="multiplication"]');

// Finding the division operator
$nodes->find('operator[name="division"]');

// Finding the modulo operator
$nodes->find('operator[name="modulo"]');

// Finding the exponential operator
$nodes->find('operator[name="pow"]');
```

## Arithmetic Assignment Operators

Like the arithmetic operators, but prepend the operator name with `assign-` on it.

```php
$add += 1;
$sub -= 1;
$div /= 1;
$mul *= 1;
$mod %= 1;
$pow **= 1;

// Finding the addition assignment operator
$nodes->find('operator[name="assign-addition"]');

// Finding the subtraction assignment operator
$nodes->find('operator[name="assign-subtraction"]');

// Finding the multiplication assignment operator
$nodes->find('operator[name="assign-multiplication"]');

// Finding the division assignment operator
$nodes->find('operator[name="assign-multiplication"]');

// Finding the modulo assignment operator
$nodes->find('operator[name="assign-modulo"]');

// Finding the exponential assignment operator
$nodes->find('operator[name="assign-pow"]');
```

## Comparison Operators

Like the arithmetic operator searching, to find a comparison operator node, just add the operator name on the name attr.

```php
$less = $a < $b;
$greater = $a > $b;
$lessEqual = $a <= $b;
$greaterEqual = $a >= $b;
$equal = $a == $b;
$identical = $a === $b;
$notEqual = $ != $b;
$notEqual = $a <> $b;
$notIdentical = $a !== $b;
$spaceship = $a <=> $b;

// Finding less than comparison operator
$nodes->find('operator[name="less"]');

// Finding greater than comparison operator
$nodes->find('operator[name="greater"]');

// Finding less than or equal comparison operator
$nodes->find('operator[name="less-equal"]');

// Finding greater than or equal comparison operator
$nodes->find('operator[name="greater-equal"]');

// Finding equal comparison operator
$nodes->find('operator[name="equal"]');

// Finding identical comparison operator
$nodes->find('operator[name="identical"]');

// Finding not equal comparison operator
$nodes->find('operator[name="not-equal"]');

// Finding not identical comparison operator
$nodes->find('operator[name="not-identical"]');

// Finding spaceship comparison operator
$nodes->find('operator[name="spaceship"]');
```
## Logical Operators

```php
$booleanAnd = $a && $b;
$booleanOr = $a || $b;
$booleanNot = !$a;
$logicalAnd = $a and $b;
$logicalOr = $a or $b;
$logicalXor = $a xor $b;

// Finding the && operator
$nodes->find('operator[name="bool-and"]');

// Finding the || operator
$nodes->find('operator[name="bool-or"]');

// Finding the ! operator
$nodes->find('operator[name="bool-not"]');

// Finding the and operator
$nodes->find('operator[name="logical-and"]');

// Finding the or operator
$nodes->find('operator[name="logical-or"]');

// Finding the xor operator
$nodes->find('operator[name="logical-xor"]');
```