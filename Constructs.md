# Constructs

Most constructs can be searched by adding the name of the construct on the name attr.

## Echo Construct

Given the following php code
```php
echo "I am being displayed";
```

Searching for the echo construct, you only need to do
```php
$echoNodes = $nodes->find('construct[name="echo"]');
```

`$echoNodes` will then be a instance of a `Nodes` class containing the echo node. If you want to get the string literal on the echo `$echoNodes->text()` will return the literal string on the echo statement.

## Return Construct

Given the following php code
```php
return "I am being returned";
```

Searching for the Return construct, you only need to do
```php
$returnNodes = $nodes->find('construct[name="echo"]');
```

`$returnNodes` will then be an instance of a `Nodes` class containing the return node.