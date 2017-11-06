# Constructs

Most constructs can be searched by adding the name of the construct on the name attr.

## echo Construct

Given the following php code
```php
echo "I am being displayed";
```

Searching for the echo construct, you only need to do
```php
$echoNodes = $nodes->find('construct[name="echo"]');
```

`$echoNodes` will then be a instance of a `Nodes` class containing the echo node. If you want to get the string literal on the echo `$echoNodes->text()` will return the literal string on the echo statement.

## Control Structures

### return Construct

Given the following php code
```php
return "I am being returned";
```

Searching for the Return construct, you only need to do
```php
$returnNodes = $nodes->find('construct[name="echo"]');
```

`$returnNodes` will then be an instance of a `Nodes` class containing the `return` node.

### if Construct

Given the following php code
```php
if (true) {
 echo "This is true";
}
```

Searching for the `if` construct, you will do
```php
$ifNodes = $nodes->find('construct[name="if"]');
```

`$ifNodes` will then be an instance of a `Nodes` class containing the `if` node.

The `if` node will include the `elseif` and `else` nodes, if there are any, on the returned nodes. So if we have
```php
$var = 1;
if ($var === 0) {
 echo "\$var is 0\n";
}
elseif ($var === 1) {
 echo "\$var is 1\n";
}
elseif ($var === 2) {
 echo "\$var is 2\n";
}
else {
 echo "\$var is any other number\n";
}
```

if we do `$nodes->find('construct[name="if"]');` then the returned nodes will include the `elseif` and the `else` nodes.

If you want to find only an `if` construct without and `elseif` or `else`. Pass additional attribute to the construct. `$nodes->find('construct[name="if", hasElseIfs="false", hasElse="false"]')`. The returned nodes will then be empty if the php code is like the one above. Set the values to true if you want to filter results that has `elseif` or `else` statements.

Note that the `true` and `false` value are string and must be quoted.

### elseif Construct

`elseif` construct can be searched like the `if` construct but without any additional attribute. `$nodes->find('construct[name="elseif"]');`. This will return all `elseif` statements on the php code.

### else Construct

`else` construct can be searched exactly like the `elseif`, just pass the `else` as the value of the `name` attribute. `$nodes->find('construct[name="else"]');`. And it will return all `else` statement on the php code.

### switch Construct

Given this code
```php
$var = 5;
switch ($var) {
  case 1:
    echo "this is 1";
    break;
  case 2:
    echo "this is 2";
    break;
  default:
    echo "this is default";
}
```

Finding `switch` construct will be like this
```php
$switchNodes = $nodes->find('construct[name="switch"]');
```

`$switchNodes` will then be an instance of the `Nodes` class of `switch` statements. Additional attribute can be passed if you want to filter the return if it has a `default` case or not. So given the php code above, doing this `$nodes->find('construct[name="switch", hasDefault => "false"]');` will return an instance of the `Nodes` class with no nodes on it. This is because the php code above has a default case, but we are searching for `switch` statement with no default case. Set it to true if you want to search for `switch` that has a default case.

### case Construct

`case` construct can be searched by doing `$nodes->find('construct[name="case"]');`. This will return all `case` construct on the php code. Additional attribute `isDefault` can be passed. Setting it to `true` will only return `default` case. Setting it to `false` will return other `case` construct that is not the default one.

### default Construct

Finding the default case on a switch statement can also be found using `$nodes->find('construct[name="default"]');`. This will return all default case nodes.

### break Construct

`break` construct can be searched by doing `$nodes->find('construct[name="break"]');`. Additional attribute `hasArgs` can be passed to further filter the result. Setting it to `true` will only return `break` statements that has arguments on it, like `break 2`. `false` value will return `break` statements with no args on it.

### continue Construct

`continue` construct can be searched by doing `$nodes->find('construct[name="continue"]');`. This will return all nodes with `continue` construct.

### while Construct

The `while` construct can be searched by doing `$nodes->find('construct[name="while"]');`. This will return all `while` loop statements.

### do-while Construct

Like the `while` construct, finding the `do-while` construct is by doing, `$nodes->find('construct[name="do-while"]');`. This will return all `do-while` loop statements.

### for Construct

The `for` construct can be searched by doing, `$nodes->find('construct[name="for"]');`. This will return all `for` loop statements.

### foreach Construct

The `foreach` construct can be search by doing `$nodes->find('construct[name="foreach"]');` This will return all `foreach` loop statements.