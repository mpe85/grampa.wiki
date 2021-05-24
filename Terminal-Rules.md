# Terminal Rules

## Empty

The empty rule consumes no input and always succeeds. It is created by calling the `empty` function.

```Kotlin
empty()
```

## Never

The never rule consumes no input and always fails. It is created by calling the `never` function.

```Kotlin
never()
```

## End of Input

The end of input rule matches the special EOI character. It is created by calling the `eoi` function.

```Kotlin
eoi()
```

## Any Character

The any character rule matches any character except the EOI character. It is created by calling the `anyChar` function.

```Kotlin
anyChar()
```

## Character

The character rule matches one specific character. It is created either by calling the `char` function or by calling the `Char::toRule` extension function.

```Kotlin
char('a')
'a'.toRule()
```

## Character Ignore Case

The character ignore case rule matches one specific character, ignoring its case. It is created either by calling the `ignoreCase` function or by calling the `Char::toIgnoreCaseRule` extension function.

```Kotlin
ignoreCase('a')
'a'.toIgnoreCaseRule()
```

## Character Range

The character range rule matches exactly one character from a range of characters. It is created either by calling the `charRange` function or by calling the `CharRange::toRule` extension function.

```Kotlin
charRange('a', 'z')
('a'..'z').toRule()
```

## Any of Characters

The any of characters rule matches exactly one character from a collection of characters. It is created by calling one of the overloaded `anyOfChars` functions.

```Kotlin
anyOfChars(listOf('a', 'b', 'c'))
anyOfChars('a', 'b', 'c')
anyOfChars("abc")
```

## None of Characters

The none of characters rule matches exactly one character that is not from a collection of characters. It is created by calling one of the overloaded `noneOfChars` functions.

```Kotlin
noneOfChars(listOf('a', 'b', 'c'))
noneOfChars('a', 'b', 'c')
noneOfChars("abc")
```

## Any Code Point

The any code point rule matches any code point except the EOI character. It is created by calling the `anyCodePoint` function.

```Kotlin
anyCodePoint()
```

## Code Point

The code point rule matches one specific code point. It is created either by calling the `codePoint` function or by calling the `Int::toRule` extension function.

```Kotlin
codePoint(97)
97.toRule()
```

## Code Point Ignore Case

The code point ignore case rule matches one specific code point, ignoring its case. It is created either by calling the `ignoreCase` function or by calling the `Int::toIgnoreCaseRule` extension function.

```Kotlin
ignoreCase(97)
97.toIgnoreCaseRule()
```

## Code Point Range

The code point range rule matches exactly one codde point from a range of code points. It is created either by calling the `codePointRange` function or by calling the `IntRange::toRule` extension function.

```Kotlin
codePointRange(97, 122)
(97..122).toRule()
```

## Any of Code Points

The any of code points rule matches exactly one code point from a collection of code points. It is created by calling one of the overloaded `anyOfCodePoints` functions.

```Kotlin
anyOfCodePoints(listOf(97, 98, 99))
anyOfCodePoints(97, 98, 99)
anyOfCodePoints("\u0061\u0062\u0063")
```

## None of Code Points

The none of code points rule matches exactly one code point that is not from a collection of code points. It is created by calling one of the overloaded `noneOfCodePoints` functions.

```Kotlin
noneOfCodePoints(listOf('a', 'b', 'c'))
noneOfCodePoints('a', 'b', 'c')
noneOfCodePoints("\u0061\u0062\u0063")
```

## String

The string rule matches one specific string. It is created by calling the `string` function or by calling the `String::toRule` extension function.

```Kotlin
string("abc")
"abc".toRule()
```

## String Ignore Case

The string ignore case rule matches one specific string, ignoring the case of each individual character. It is created by calling the `ignoreCase` function or by calling the `String::toIgnoreCaseRule` extension function.

```Kotlin
ignoreCase("abc")
"abc".toIgnoreCaseRule()
```

## Regular Expression (Regex)

The regular expression rule matches a given regular expression.
See the [java.util.regex.Pattern](https://docs.oracle.com/en/java/javase/16/docs/api/java.base/java/util/regex/Pattern.html) documentation for detail.
It is created by calling the `regex` function or by calling the `String::toRegexRule` extension function.

```Kotlin
regex("[abc]{3}")
"[abc]{3}".toRegexRule()
```

## Strings

The strings rule matches one string from a collection of strings. It is created by calling one of the overloaded `strings` functions.

```Kotlin
strings(listOf("abc", "def", "xyz"))
strings("abc", "def", "xyz")
```

## Strings Ignore Case

The strings ignore case rule matches one string from a collection of strings, ignoring the case of each individual character. It is created by calling one of the overloaded `ignoreCase` functions.

```Kotlin
ignoreCase(listOf("abc", "def", "xyz"))
ignoreCase("abc", "def", "xyz")
```

## ASCII

The ASCII rule matches one ASCII character. It is created by calling the `ascii` function.

```Kotlin
ascii()
```

## Basic Multilingual Plane (BMP)

The BMP rule matches one BMP character. See [Plane (Unicode)](https://en.wikipedia.org/wiki/Plane_(Unicode)) for detail. It is created by calling the `bmp` function.

```Kotlin
bmp()
```

## Digit

The digit rule matches one digit character. It is created by calling the `digit` function.

```Kotlin
digit()
```

## Java Identifier Start

The Java identifier start rule matches one character which is valid to be the first character of a Java identifier.
See [java.util.Character::isJavaIdentifierPart(int)](https://docs.oracle.com/en/java/javase/16/docs/api/java.base/java/lang/Character.html#isJavaIdentifierPart(int)) for detail.
It is created by calling the `javaIdentifierStart` function.

```Kotlin
javaIdentifierStart()
```

## Java Identifier Part

The Java identifier part rule matches one character which is valid to be part of a Java identifier, other than the first character.
See [java.util.Character::isJavaIdentifierPart(int)] (https://docs.oracle.com/en/java/javase/16/docs/api/java.base/java/lang/Character.html#isJavaIdentifierPart(int)) for detail.
It is created by calling the `javaIdentifierPart` function.

```Kotlin
javaIdentifierPart()
```

## Letter

The letter rule matches one letter character. It is created by calling the `letter` function.

```Kotlin
letter()
```

## Letter or Digit

The letter or digit rule matches one letter or one digit character. It is created by calling the `letterOrDigit` function.

```Kotlin
letterOrDigit()
```

## Printable

The printable or digit rule matches one printable character. It is created by calling the `printable` function.

```Kotlin
printable()
```

## Space Character

The space character rule matches one space character. It is created by calling the `spaceChar` function.

```Kotlin
spaceChar()
```

## Whitespace

The whitespace rule matches one whitespace character. It is created by calling the `whitespace` function.

```Kotlin
whitespace()
```

## Whitespace

The whitespace rule matches one whitespace character. It is created by calling the `whitespace` function.

```Kotlin
whitespace()
```

## Carriage Return

The carriage return rule exactly matches the `\r` character. It is created by calling the `cr` function.

```Kotlin
cr()
```

## Line Feed

The line feed rule exactly matches the `\n` character. It is created by calling the `lf` function.

```Kotlin
lf()
```

## Carriage Return Line Feed

The carriage return line feed rule exactly matches the `\r` character followed by the `\n` character. It is created by calling the `crlf` function.

```Kotlin
crlf()
```