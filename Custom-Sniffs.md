Currently the Hostnet PHPCS standard contains a total of 127 sniffs, of which 16 are custom made ones.

Table of Contents
-----------------
- [Abstract class must be prefixed with Abstract](#abstract-class-must-be-prefixed-with-abstract)
- [Class and Namespace must be in PascalCase](#class-and-namespace-must-be-in-pascalcase)
- [Interface must be postfixed with Interface](#interface-must-be-postfixed-with-interface)
- [No vertical whitespace between use statements](#no-vertical-whitespace-between-use-statements)
- [Only one use statement per line](#only-one-use-statement-per-line)
- [Protected properties are not allowed](#protected-properties-are-not-allowed)
- [Trait must be postfixed with Trait](#trait-must-be-postfixed-with-trait)
- [Use statements alphabetically ordered](#use-statements-alphabetically-ordered)
- [Variable and property must be in snake case](#variable-and-property-must-be-in-snake-case)
- [@covers fully qualified name](#covers-fully-qualified-name)
- [@covers counter part](#covers-counter-part)
- [File comment copyright](#file-comment-copyright)
- [Declares strict](#declares-strict)
- [Return type declaration](#return-type-declaration)
- [Method name starts with 'getis'](#method-name-starts-with-getis)
- [PHPUnit Namespace](#phpunit-namespace)

Abstract class must be prefixed with Abstract
---------------------------------------------
- Related class: [`Hostnet\Sniffs\Classes\AbstractClassMustBePrefixedWithAbstractSniff`](/src/Hostnet/Sniffs/Classes/AbstractClassMustBePrefixedWithAbstractSniff.php)
- Name of the sniff: `Hostnet.Classes.AbstractClassMustBePrefixedWithAbstract`

**Incorrect example :x:**

```php
abstract class MyClass
{
    public abstract function getEntityManager();
}
```

**Correct example :+1:**

```php
abstract class AbstractMyClass
{
    public abstract function getEntityManager();
}
```

Class and Namespace must be in PascalCase
-----------------------------------------
- Related class: [`Hostnet\Sniffs\Classes\ClassAndNamespaceMustBeInPascalCaseSniff`](/src/Hostnet/Sniffs/Classes/ClassAndNamespaceMustBeInPascalCaseSniff.php)
- Name of the sniff: `Hostnet.Classes.ClassAndNamespaceMustBeInPascalCase`

**Incorrect example :x:**

```php
namespace This\IS\a\BAD\namespaceE;

class MyClassIs09LookingFaULty
{
}
```

**Correct example :+1:**

```php
namespace This\Is\A\Good\NameSpaceE;

class MyClassIsLookingGood
{
}
```

Interface must be postfixed with Interface
------------------------------------------
- Related class: [`Hostnet\Sniffs\Classes\InterfaceMustBePostfixedWithInterfaceSniff`](/src/Hostnet/Sniffs/Classes/InterfaceMustBePostfixedWithInterfaceSniff.php)
- Name of the sniff: `Hostnet.Classes.InterfaceMustBePostfixedWithInterface`

**Incorrect example :x:**

```php
interface MyClass
{
}
```

**Correct example :+1:**

```php
interface MyClassInterface
{
}
```

No vertical whitespace between use statements
---------------------------------------------
- Related class: [`Hostnet\Sniffs\Classes\NoVerticalWhitespaceBetweenUseStatementsSniff`](/src/Hostnet/Sniffs/Classes/NoVerticalWhitespaceBetweenUseStatementsSniff.php)
- Name of the sniff: `Hostnet.Classes.NoVerticalWhitespaceBetweenUseStatements`

**Incorrect example :x:**

```php
use SomeSpace; // comment
use MoreSpace;

use  LostIn\Space;
```

**Correct example :+1:**

```php
use SomeSpace; // comment
use MoreSpace;
use  LostIn\Space;
```

Only one use statement per line
-------------------------------
- Related class: [`Hostnet\Sniffs\Classes\OnlyOneUseStatementPerLineSniff`](/src/Hostnet/Sniffs/Classes/OnlyOneUseStatementPerLineSniff.php)
- Name of the sniff: `Hostnet.Classes.OnlyOneUseStatementPerLine`

**Incorrect example :x:**

```php
use SomeOtherSpace as Hello, ThisShouldNotBeHere;
```

**Correct example :+1:**

```php
use SomeOtherSpace as Hello;
```

Protected properties are not allowed
------------------------------------
- Related class: [`Hostnet\Sniffs\Classes\ProtectedPropertiesAreNotAllowedSniff`](/src/Hostnet/Sniffs/Classes/ProtectedPropertiesAreNotAllowedSniff.php)
- Name of the sniff: `Hostnet.Classes.ProtectedPropertiesAreNotAllowed`

**Incorrect example :x:**

```php
    private $bar;

    protected $foo;

    public $public_variable;
```

**Correct example :+1:**

```php
    private $bar;

    public $public_variable;
```

Trait must be postfixed with Trait
----------------------------------
- Related class: [`Hostnet\Sniffs\Classes\TraitMustBePostfixedWithTraitSniff`](/src/Hostnet/Sniffs/Classes/TraitMustBePostfixedWithTraitSniff.php)
- Name of the sniff: `Hostnet.Classes.TraitMustBePostfixedWithTrait`

**Incorrect example :x:**

```php
trait MyClass
{
}
```

**Correct example :+1:**

```php
trait MyClassTrait
{
}
```

Use statements alphabetically ordered
-------------------------------------
- Related class: [`Hostnet\Sniffs\Classes\UseStatementsAlphabeticallyOrderedSniff`](/src/Hostnet/Sniffs/Classes/UseStatementsAlphabeticallyOrderedSniff.php)
- Name of the sniff: `Hostnet.Classes.UseStatementsAlphabeticallyOrdered`

**Incorrect example :x:**

```php
use A;
use C;
use B;
```

**Correct example :+1:**

```php
use A;
use B;
use C;
```

Variable and property must be in snake case
-------------------------------------------
- Related class: [`Hostnet\Sniffs\Classes\VariableAndPropertyMustBeInSnakeCaseSniff`](/src/Hostnet/Sniffs/Classes/VariableAndPropertyMustBeInSnakeCaseSniff.php)
- Name of the sniff: `Hostnet.Classes.VariableAndPropertyMustBeInSnakeCase`

**Incorrect example :x:**

```php
private $badProperty;
```

**Correct example :+1:**

```php
private $good_property;
```

@covers fully qualified name
----------------------------
- Related class: [`Hostnet\Sniffs\Commenting\AtCoversFullyQualifiedNameSniff`](/src/Hostnet/Sniffs/Commenting/AtCoversFullyQualifiedNameSniff.php)
- Name of the sniff: `Hostnet.Commenting.AtCoversFullyQualifiedName`

**Incorrect example :x:**

```php
/**
 * @covers Hostnet\Test\TestUnit\Bad
 */
```

**Correct example :+1:**

```php
/**
 * @covers \Hostnet\Test\TestUnit\Good
 */
```

@covers counter part
----------------------------
- Related class: [`Hostnet\Sniffs\Commenting\AtCoversCounterPartSniff`](/src/Hostnet/Sniffs/Commenting/AtCoversCounterPartSniff.php)
- Name of the sniff: `Hostnet.Commenting.AtCoversCounterPart`

**Incorrect example :x:**

```php
namespace Foo;

class Bar
{
}
```

```php
namespace Foo;

class BarTest
{
}
```

**Correct example :+1:**

```php
namespace Foo;

class Bar
{
}
```

```php
namespace Foo;

/**
 * @covers \Foo\Bar
 */
class BarTest
{
}
```

File comment copyright
----------------------
- Related class: [`Hostnet\Sniffs\Commenting\FileCommentCopyrightSniff`](/src/Hostnet/Sniffs/Commenting/FileCommentCopyrightSniff.php)
- Name of the sniff: `Hostnet.Commenting.FileCommentCopyright`
- parameters:
    - `years`: Which years should be noted for the copyright, if not configured the _years is 'calculated'
    - `copyright_holder`: The legal holder of the copyright.
    - `copyright_tag`: The 'name' of the tag to search for. [phpDocumenter](https://www.phpdoc.org/) uses @copyright.

**Incorrect example :x:**

```php
<?php
/**
 * Test1234
 */
class abc {

}
```

**Correct example :+1:**

```php
/**
 * @copyright 2017 Hostnet B.V.
 */

/**
 * Test1234
 */
class abc {

}
```

Declares strict
---------------
- Related class: [`Hostnet\Sniffs\Declares\StrictSniff`](/src/Hostnet/Sniffs/Declares/StrictSniff.php)
- Name of the sniff: `Hostnet.Declares.Strict`

**Incorrect example :x:**

```php
<?php
    echo 'hi there';
?>
```

**Correct example :+1:**

```php
<?php
declare(strict_types=1);
```

Return type declaration
-----------------------
- Related class: [`Hostnet\Sniffs\Functions\ReturnTypeDeclarationSniff`](/src/Hostnet/Sniffs/Functions/ReturnTypeDeclarationSniff.php)
- Name of the sniff: `Hostnet.Functions.ReturnTypeDeclaration`
- Parameters:
    - `closing_parenthesis_colon_spacing`: spacing between the function's closing parenthesis and colon.
    - `colon_return_type_spacing`: spacing between the colon and the return type.

**Incorrect example :x:**

```php
    public function this() : string
    {
        return;
    }
```

**Correct example :+1:**

```php
    public function this(): string
    {
        return;
    }
```

Method name starts with 'getis'
-------------------------------
- Related class: [`Hostnet\Sniffs\NamingConventions\MethodNameStartsWithGetIsSniff`](/src/Hostnet/Sniffs/NamingConventions/MethodNameStartsWithGetIsSniff.php)
- Name of the sniff: `Hostnet.NamingConventions.MethodNameStartsWithGetIs`

**Incorrect example :x:**

```php
  protected function getIsStuff()
  {
  }
```

**Correct example :+1:**

```php
  protected function isStuff()
  {
  }
```

PHPUnit Namespace
-----------------
This test was added during the transition between PHPUnit 6 and 7 to ensure that the right `TestCase`-file is being used.
- Related class: [`Hostnet\Sniffs\PhpUnit\NamespaceSniff`](/src/Hostnet/Sniffs/PhpUnit/NamespaceSniff.php)
- Name of the sniff: `Hostnet.PhpUnit.Namespace`

**Incorrect example :x:**

```php
class NamespaceTest extends PHPUnit_Framework_TestCase
```

**Correct example :+1:**

```php
class NamespaceTest extends TestCase
```
