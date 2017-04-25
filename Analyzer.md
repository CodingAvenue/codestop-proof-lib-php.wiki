# Analyzer

The Analyzer class checks the php file for any **PSR2 Coding Standard** violations and **Mess Detection**.

## Methods

### codingStandard

```php
use CodingAvenue\Proof\Code;

$code = new Code();
$analyzer = $code->analyzer();

$result = $analyzer->codingStandard();
```

`$result` will be an array of violations of the **PSR2 Coding Standard**. Each element of the array is an array with the following keys

 - **message** - The actual violation message.
 - **line** - The line number from the code where the violation is found.
 - **column** - The column number from the code where the violation is found.

`codingStandard()` method accepts an optional parameter `$option` which is an array. Current supported option is `skipEndTagMessage` which ignores the violation for code that has no php end tag `?>` at the end of the Php file.

### messDetection

```php
use CodingAvenue\Proof\Code;

$code = new Code();
$analyzer = $code->analyzer();

$result = $analyzer->messDetection();
```

`$result` will be an array of violations for possible potential problems on the code. Each element of the array is an array with the following keys

 - **message** - The actual violation message.
 - **beginLine** - The line where the violation started.
 - **endLine** - The line where the violation ends.

`messDetection()` accepts an optional parameter `$rules`, which is an array of rules to be used for detecting possible problems on the code. The following are the supported rules

 - `cleancode`
 - `codesize`
 - `controversial`
 - `design`
 - `naming`
 - `unusedcode`

By default, all rules are applied to the PHP file.