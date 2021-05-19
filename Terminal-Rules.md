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

## Any Code Point

The any code point rule matches any code point except the EOI character. It is created by calling the `anyCodePoint` function.

```Kotlin
anyCodePoint()
```

## Character

The character rule matches one specific character. It is created either by calling the `char` function or by calling the Char::toRule extension function.

```Kotlin
char('a')
'a'.toRule()
```

## Character Ignore Case

The character ignore case rule matches one specific character, ignoring its case. It is created either by calling the `ignoreCase` function or by calling the Char::toIgnoreCaseRule extension function.

```Kotlin
ignoreCase('a')
'a'.toIgnoreCaseRule()
```

## Character Range

The character range rule for characters matches exactly one character from within a range of characters. It is created either by calling the `charRange` function or by calling the CharRange::toRule extension function.

```Kotlin
range('a', 'z')
('a'..'z').toRule()
```