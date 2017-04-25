# Coding Avenue PHP Proof Library

A PHP Proof Library that can parse, analyze, and evaluate a given php file. It aims to help PHP course authors of CA School on validating user's answers. Having said that, this library is ideally used inside your PHPUnit tests.

## PHP Proof Library has 3 main components

 - **Parse** - Parses the php file and can traverse through it to be able to understand fully what is on the code.
 - **Analyze** - Analyze the php file if it follows the PSR2 Coding Standard and Mess Detection.
 - **Evaluate** - Evaluates the php file and gives back the output, returned value or error.

## Installation

To install via Composer add the following to your `composer.json` file
```
{
     "repositories": [
          {
              "type": "git",
              "url": "https://github.com/CodingAvenue/ca-school-php-proof"
          }
     ],
     "require": {
          "codingavenue/php-proof": "0.0.7"
     }
}
```
Then do `composer update`. Once composer has finish, you are now ready to use this awesome library!