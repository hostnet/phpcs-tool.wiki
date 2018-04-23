Currently the Hostnet PHPCS standard contains a total of 127 sniffs, of which 111 are imported.

Table of Contents
-----------------
- [Generic (37 sniffs)](#generic-37-sniffs)
- [PEAR (3 sniffs)](#pear-3-sniffs)
- [PSR1 (3 sniffs)](#psr1-3-sniffs)
- [PSR2 (12 sniffs)](#psr2-12-sniffs)
- [SlevomatCodingStandard (22 sniffs)](#slevomatcodingstandard-22-sniffs)
- [Squiz (34 sniffs)](#squiz-34-sniffs)

Generic (37 sniffs)
-------------------
* Generic.Arrays.DisallowLongArraySyntax
* Generic.Classes.DuplicateClassName
* Generic.CodeAnalysis.EmptyStatement
* Generic.CodeAnalysis.ForLoopShouldBeWhileLoop
* Generic.CodeAnalysis.ForLoopWithTestFunctionCall
* Generic.CodeAnalysis.JumbledIncrementer
* Generic.CodeAnalysis.UnconditionalIfStatement
* Generic.CodeAnalysis.UnnecessaryFinalModifier
* Generic.CodeAnalysis.UselessOverridingMethod
* Generic.ControlStructures.InlineControlStructure
* Generic.Files.ByteOrderMark
* Generic.Files.InlineHTML
* Generic.Files.LineEndings
* Generic.Files.LineLength
* Generic.Files.OneClassPerFile
* Generic.Files.OneInterfacePerFile
* Generic.Formatting.DisallowMultipleStatements
* Generic.Formatting.MultipleStatementAlignment
* Generic.Formatting.SpaceAfterCast
* Generic.Functions.CallTimePassByReference
* Generic.Functions.FunctionCallArgumentSpacing
* Generic.Metrics.CyclomaticComplexity
* Generic.Metrics.NestingLevel
* Generic.NamingConventions.ConstructorName
* Generic.NamingConventions.UpperCaseConstantName
* Generic.PHP.BacktickOperator
* Generic.PHP.CharacterBeforePHPOpeningTag
* Generic.PHP.DeprecatedFunctions
* Generic.PHP.DisallowShortOpenTag
* Generic.PHP.ForbiddenFunctions
* Generic.PHP.LowerCaseConstant
* Generic.PHP.LowerCaseKeyword
* Generic.PHP.NoSilencedErrors
* Generic.PHP.SAPIUsage
* Generic.Strings.UnnecessaryStringConcat
* Generic.WhiteSpace.DisallowTabIndent
* Generic.WhiteSpace.ScopeIndent

PEAR (3 sniffs)
---------------
* PEAR.Commenting.InlineComment
* PEAR.Files.IncludingFile
* PEAR.Functions.ValidDefaultValue

PSR1 (3 sniffs)
---------------
* PSR1.Classes.ClassDeclaration
* PSR1.Files.SideEffects
* PSR1.Methods.CamelCapsMethodName

PSR2 (12 sniffs)
----------------
* PSR2.Classes.ClassDeclaration
* PSR2.Classes.PropertyDeclaration
* PSR2.ControlStructures.ControlStructureSpacing
* PSR2.ControlStructures.ElseIfDeclaration
* PSR2.ControlStructures.SwitchDeclaration
* PSR2.Files.ClosingTag
* PSR2.Files.EndFileNewline
* PSR2.Methods.FunctionCallSignature
* PSR2.Methods.FunctionClosingBrace
* PSR2.Methods.MethodDeclaration
* PSR2.Namespaces.NamespaceDeclaration
* PSR2.Namespaces.UseDeclaration

SlevomatCodingStandard (22 sniffs)
----------------------------------
* [SlevomatCodingStandard.Arrays.TrailingArrayComma](https://github.com/slevomat/coding-standard#slevomatcodingstandardarraystrailingarraycomma-)
* [SlevomatCodingStandard.Classes.UnusedPrivateElements](https://github.com/slevomat/coding-standard#slevomatcodingstandardclassesunusedprivateelements-)
    * Excluding `SlevomatCodingStandard.Classes.UnusedPrivateElements.WriteOnlyProperty`
    * Excluding `SlevomatCodingStandard.Classes.UnusedPrivateElements.UnusedProperty`
* [SlevomatCodingStandard.Commenting.DocCommentSpacing](https://github.com/slevomat/coding-standard#slevomatcodingstandardcommentingdoccommentspacing-)
    * Excluding `SlevomatCodingStandard.Commenting.DocCommentSpacing.IncorrectLinesCountBetweenDescriptionAndAnnotations`
    * Excluding `SlevomatCodingStandard.Commenting.DocCommentSpacing.IncorrectLinesCountBetweenDifferentAnnotationsTypes`
* [SlevomatCodingStandard.Commenting.EmptyComment](https://github.com/slevomat/coding-standard#slevomatcodingstandardcommentingemptycomment-)
* [SlevomatCodingStandard.Commenting.ForbiddenAnnotations](https://github.com/slevomat/coding-standard#slevomatcodingstandardcommentingforbiddenannotations-)
    * The following are not allowed: `@api, @author, @category, @created, @license, @package, @since, @subpackage, @version`
* [SlevomatCodingStandard.Commenting.ForbiddenComments](https://github.com/slevomat/coding-standard#slevomatcodingstandardcommentingforbiddencomments-)
    * The following patterns are not allowed: `~^Created by \S+\.\z~i` and `~^\S+ [gs]etter\.\z~i`
* [SlevomatCodingStandard.Commenting.InlineDocCommentDeclaration](https://github.com/slevomat/coding-standard#slevomatcodingstandardcommentinginlinedoccommentdeclaration-)
* [SlevomatCodingStandard.ControlStructures.EarlyExit](https://github.com/slevomat/coding-standard#slevomatcodingstandardcontrolstructuresearlyexit-)
* [SlevomatCodingStandard.ControlStructures.LanguageConstructWithParentheses](https://github.com/slevomat/coding-standard#slevomatcodingstandardcontrolstructureslanguageconstructwithparentheses-)
* [SlevomatCodingStandard.ControlStructures.NewWithParentheses](https://github.com/slevomat/coding-standard#slevomatcodingstandardcontrolstructuresnewwithparentheses-)
* [SlevomatCodingStandard.ControlStructures.RequireNullCoalesceOperator](https://github.com/slevomat/coding-standard#slevomatcodingstandardcontrolstructuresrequirenullcoalesceoperator-)
* [SlevomatCodingStandard.Exceptions.DeadCatch](https://github.com/slevomat/coding-standard#slevomatcodingstandardexceptionsdeadcatch)
* [SlevomatCodingStandard.Exceptions.ReferenceThrowableOnly](https://github.com/slevomat/coding-standard#slevomatcodingstandardexceptionsreferencethrowableonly-)
* [SlevomatCodingStandard.Namespaces.AlphabeticallySortedUses](https://github.com/slevomat/coding-standard#slevomatcodingstandardnamespacesalphabeticallysorteduses-)
* [SlevomatCodingStandard.Namespaces.DisallowGroupUse](https://github.com/slevomat/coding-standard#slevomatcodingstandardnamespacesdisallowgroupuse)
* [SlevomatCodingStandard.Namespaces.UseDoesNotStartWithBackslash](https://github.com/slevomat/coding-standard#slevomatcodingstandardnamespacesusedoesnotstartwithbackslash-)
* [SlevomatCodingStandard.Namespaces.UseFromSameNamespace](https://github.com/slevomat/coding-standard#slevomatcodingstandardnamespacesusefromsamenamespace-)
* [SlevomatCodingStandard.PHP.TypeCast](https://github.com/slevomat/coding-standard#slevomatcodingstandardphptypecast-)
* [SlevomatCodingStandard.TypeHints.DeclareStrictTypes](https://github.com/slevomat/coding-standard#slevomatcodingstandardtypehintsdeclarestricttypes-)
* [SlevomatCodingStandard.TypeHints.LongTypeHints](https://github.com/slevomat/coding-standard#slevomatcodingstandardtypehintslongtypehints-)
* [SlevomatCodingStandard.TypeHints.ReturnTypeHintSpacing](https://github.com/slevomat/coding-standard#slevomatcodingstandardtypehintsreturntypehintspacing-)
* [SlevomatCodingStandard.Types.EmptyLinesAroundTypeBraces](https://github.com/slevomat/coding-standard#slevomatcodingstandardtypesemptylinesaroundtypebraces-)

Squiz (34 sniffs)
-----------------
* Squiz.Arrays.ArrayBracketSpacing
* Squiz.Arrays.ArrayDeclaration
    * Excluding `Squiz.Arrays.ArrayDeclaration.DoubleArrowNotAligned`
    * Excluding `Squiz.Arrays.ArrayDeclaration.KeyNotAligned`
    * Excluding `Squiz.Arrays.ArrayDeclaration.SingleLineNotAllowed`
    * Excluding `Squiz.Arrays.ArrayDeclaration.NoKeySpecified`
    * Excluding `Squiz.Arrays.ArrayDeclaration.CloseBraceNotAligned`
    * Excluding `Squiz.Arrays.ArrayDeclaration.ValueNotAligned`
    * Excluding `Squiz.Arrays.ArrayDeclaration.MultiLineNotAllowed`
    * Excluding `Squiz.Arrays.ArrayDeclaration.ValueNoNewline`
    * Excluding `Squiz.Arrays.ArrayDeclaration.FirstValueNoNewline`
    * Excluding `Squiz.Arrays.ArrayDeclaration.NoCommaAfterLast`
    * Excluding `Squiz.Arrays.ArrayDeclaration.CloseBraceNewLine`
* Squiz.Classes.ClassFileName
* Squiz.Classes.DuplicateProperty
* Squiz.Classes.SelfMemberReference
* Squiz.Classes.ValidClassName
* Squiz.Commenting.DocCommentAlignment
    * Excluding `Squiz.Commenting.DocCommentAlignment.SpaceAfterStar`
* Squiz.ControlStructures.ControlSignature
* Squiz.ControlStructures.ForEachLoopDeclaration
* Squiz.ControlStructures.ForLoopDeclaration
* Squiz.ControlStructures.LowercaseDeclaration
* Squiz.Functions.FunctionDeclaration
* Squiz.Functions.FunctionDeclarationArgumentSpacing
* Squiz.Functions.GlobalFunction
* Squiz.Functions.LowercaseFunctionKeywords
* Squiz.Functions.MultiLineFunctionDeclaration
* Squiz.Operators.ValidLogicalOperators
* Squiz.PHP.GlobalKeyword
* Squiz.PHP.InnerFunctions
* Squiz.PHP.LowercasePHPFunctions
* Squiz.PHP.NonExecutableCode
* Squiz.Scope.MethodScope
* Squiz.Scope.StaticThisUsage
* Squiz.Strings.ConcatenationSpacing
* Squiz.Strings.EchoedStrings
* Squiz.WhiteSpace.CastSpacing
* Squiz.WhiteSpace.ControlStructureSpacing
* Squiz.WhiteSpace.FunctionOpeningBraceSpace
* Squiz.WhiteSpace.LanguageConstructSpacing
* Squiz.WhiteSpace.LogicalOperatorSpacing
* Squiz.WhiteSpace.ObjectOperatorSpacing
* Squiz.WhiteSpace.ScopeClosingBrace
* Squiz.WhiteSpace.ScopeKeywordSpacing
* Squiz.WhiteSpace.SuperfluousWhitespace
