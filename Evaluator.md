# Evaluator

The Evaluator class evaluates the Php File.

```php
use CodingAvenue\Proof\Code;

$code = new Code();
$evaluator = $code->evaluator();

$result = $evaluator->evaluate();
```

`$result` will be an array with the following keys

 - **result** - The result of the evaluated code. This is the returned value of the code before it exits.
 - **output** - The output of the evaluated code. This is anything that is normally printed to your screen if you run the php file  yourself.
 - **error** - If the evaluated code result to any error, the error can be access through this.

`evaluate()` accepts an optional parameter `$code` which is an additional string of code that will be appended to the actual code. This is useful if you wanted to check if a given function actually gives you the desired result.

Given the following code, note that for the purpose of this WIKI the code is very simple

```php
function add($firstNumber, $secondNumber)
{
  return $firstNumber + $secondNumber;
}
```

It's very hard for us to prove that the `add()` function will actually add the two numbers. Unless we actually test it by calling the `add()` function itself. This is where the optional line of code can come in handy.

```php
use CodingAvenue\Proof\Code;

$code = new Code();
$evaluator = $code->evaluator();

$result = $evaluator->evaluate('add(1,1)');
```

The result will then be
```php
array(
 [result] => 2,
 [output] => ''
)
```

As you can see, you can now prove that the `add()` function is adding the two parameters.