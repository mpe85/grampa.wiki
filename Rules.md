# Non-Terminal Rules

## Ordered Sequence

The sequence rule calls all its child rules in the order they were passed to the sequence rule. It is successful if all child rules are successful. If at least one child rule fails, the sequence rule fails. A sequence rule with no child rules always succeeds.
A sequence rule may be constructed by calling one of the overloaded `sequence` functions, the infix function `Rule::and` or the operator function `Rule::plus`.
```kotlin
sequence(rule1, rule2, rule3)
sequence(listOf((rule1, rule2, rule3))
rule1 and rule2 and rule3
rule1 + rule2 + rule3
```
Note that both the `and` function and the `plus` function can generate only a sequence rule with exactly two child rules, namely with its left and its right operands. This means for example `rule1 and rule2 and rule3` is equivalent to `sequence(sequence(rule1, rule2), rule3)`.

## Ordered Choice

The choice rule calls its child rules one by one until one child rule succeeds. This means that if a choice rule has multiple child rules that are successful, then the first successful rule is chosen. Only if all child rules fail, the choice rule fails. A choice rule without any child rules always succeeds.
A choice rule may be constructed by calling one of the overloaded `choice` functions, or the infix function `Rule::or`.

```kotlin
choice(rule1, rule2, rule3)
choice(listOf((rule1, rule2, rule3))
rule1 or rule2 or rule3
```
Note that the `or` function can generate only a choice rule with exactly two child rules, namely with its left and its right operand. This means for example `rule1 or rule2 or rule3` is equivalent to `choice(choice(rule1, rule2), rule3)`.

## Optional

The optional rule has exactly one child rule. Regardless of whether the child rule succeeds or fails, in both cases the optional rule succeeds.
An optional rule may be created using the `optional` function or alternatively using the range `0..1` or `max(1)` in conjunction with the operator function `IntRange::times` respectively `UnboundedRange::times`.

```kotlin
optional(rule)
(0..1) * rule
max(1) * rule
```

## Zero or More

The zero-or-more rule has exactly one child rule. It tries to apply its child rule repeatedly until it fails. However, it does not matter how many times the child rule was finally executed, in all cases the zero-or-more rule is successful.
A zero-or-more rule may be created using the `zeroOrMore` function or alternatively using the unbounded range `min(0)` in conjunction with the operator function `UnboundedRange::times`.

```kotlin
zeroOrMore(rule)
min(0) * rule
```

## One or More

The one-or-more rule has exactly one child rule. It tries to apply its child rule repeatedly until it fails. However, the one-or-more rule succeeds if its child rule could be successfully executed at least one time.
A one-or-more rule may be created using the `oneOrMore` function or alternatively using the unbounded range `min(1)` in conjunction with the operator function `UnboundedRange::times`.

```kotlin
oneOrMore(rule)
min(1) * rule
```

## Test

The test rule (aka And-Predicate) has exactly one child rule. It invokes that child rule, and succeeds if the child rule succeeds and fails if the child rule fails. In both cases the test rule never consumes any input, i.e. after the child rule has been executed the parser context is reset to its prior state.
A test rule may be created using the `test` function or alternatively by calling the extension function `Rule::toTest` on a rule object.

```kotlin
test(rule)
rule.toTest()
```

## Test Not

The test-not rule (aka Not-Predicate) has exactly one child rule. It invokes that child rule, and succeeds if the child rule fails and fails if the child rule succeeds. In both cases the test-not rule never consumes any input, i.e. after the child rule has been executed the parser context is reset to its prior state.
A test-not rule may be created using the `testNot` function or alternatively by calling the extension function `Rule::toTestNot` on a rule object, or by applying the unary `!` operator to a rule object.

```kotlin
testNot(rule)
rule.toTestNot()
!rule
```

## Repeat

The repeat rule executes its child rule repeatedly. It is successful if the number of repeats is between a given minimum and maximum (inclusive).
A repeat rule may be constructed by calling one of the overloaded `repeat` functions, or by using one of the operator functions `Int::times`, `IntRange::times` or `UnboundedRange::times`. Note that `UnboundedRange` is a type defined by Grampa, which unlike IntRange does not need to have an upper bound, and therefore can be unbounded. An instance of it can be created by calling one of the helper functions `min`, `max` or `range`.

```kotlin
repeat(rule, n = 3)
repeat(rule, min = 3, max = 5)
3 * rule
(3..5) * rule
min(3) * rule // max is unbounded
max(5) * rule // min is 0
range(min = 3, max = 5) * rule
range(min = 3) * rule // unbounded
```

## Conditional

The conditional rule executes its `thenRule` if its condition evaluates to `true`, otherwise it executes its `elseRule`. Note that the `elseRule` is optional, in this case the conditional rule executes nothing and succeeds if its condition evaluates to `false`.
A conditional rule may be created by calling one of the overloaded `conditional` functions.

```kotlin
conditional({ ctx -> booleanExpression }, thenRule, elseRule)
conditional({ ctx -> booleanExpression }, thenRule)
```

# Terminal Rules

## Empty

The empty rule consumes no input and always succeeds. It is created by calling the `empty` function.

```kotlin
empty()
```

## Never

The never rule consumes no input and always fails. It is created by calling the `never` function.

```kotlin
never()
```

## End of Input

The end of input rule consumes the special EOI character. It is created by calling the `eoi` function.

```kotlin
eoi()
```

## Any Character

The any character rule consumes any character except the EOI character. It is created by calling the `anyChar` function.

```kotlin
anyChar()
```

## Character

The character rule consumes one specific character. It is created either by calling the `char` function or by calling the `Char::toRule` extension function.

```kotlin
char('a')
'a'.toRule()
```

## Character Ignore Case

The character ignore case rule consumes one specific character, ignoring its case. It is created either by calling the `charIgnoreCase` function or by calling the `Char::toIgnoreCaseRule` extension function.

```kotlin
charIgnoreCase('a')
'a'.toIgnoreCaseRule()
```

## Character Range

The character range rule consumes exactly one character from a range of characters. It is created either by calling the `charRange` function or by calling the `CharRange::toRule` extension function.

```kotlin
charRange('a', 'z')
('a'..'z').toRule()
```

## Any of Characters

The any of characters rule consumes exactly one character from a collection of characters. It is created by calling one of the overloaded `anyOfChars` functions.

```kotlin
anyOfChars(listOf('a', 'b', 'c'))
anyOfChars('a', 'b', 'c')
anyOfChars("abc")
```

## None of Characters

The none of characters rule consumes exactly one character that is not from a collection of characters. It is created by calling one of the overloaded `noneOfChars` functions.

```kotlin
noneOfChars(listOf('a', 'b', 'c'))
noneOfChars('a', 'b', 'c')
noneOfChars("abc")
```

## Any Code Point

The any code point rule consumes any code point except the EOI character. It is created by calling the `anyCodePoint` function.

```kotlin
anyCodePoint()
```

## Code Point

The code point rule consumes one specific code point. It is created either by calling the `codePoint` function or by calling the `Int::toRule` extension function.

```kotlin
codePoint(97)
97.toRule()
```

## Code Point Ignore Case

The code point ignore case rule consumes one specific code point, ignoring its case. It is created either by calling the `codePointIgnoreCase` function or by calling the `Int::toIgnoreCaseRule` extension function.

```kotlin
codePointIgnoreCase(97)
97.toIgnoreCaseRule()
```

## Code Point Range

The code point range rule consumes exactly one codde point from a range of code points. It is created either by calling the `codePointRange` function or by calling the `IntRange::toRule` extension function.

```kotlin
codePointRange(97, 122)
(97..122).toRule()
```

## Any of Code Points

The any of code points rule consumes exactly one code point from a collection of code points. It is created by calling one of the overloaded `anyOfCodePoints` functions.

```kotlin
anyOfCodePoints(listOf(97, 98, 99))
anyOfCodePoints(97, 98, 99)
anyOfCodePoints("\u0061\u0062\u0063")
```

## None of Code Points

The none of code points rule consumes exactly one code point that is not from a collection of code points. It is created by calling one of the overloaded `noneOfCodePoints` functions.

```kotlin
noneOfCodePoints(listOf('a', 'b', 'c'))
noneOfCodePoints('a', 'b', 'c')
noneOfCodePoints("\u0061\u0062\u0063")
```

## String

The string rule consumes one specific string. It is created by calling the `string` function or by calling the `String::toRule` extension function.

```kotlin
string("abc")
"abc".toRule()
```

## String Ignore Case

The string ignore case rule consumes one specific string, ignoring the case of each individual character. It is created by calling the `stringIgnoreCase` function or by calling the `String::toIgnoreCaseRule` extension function.

```kotlin
stringIgnoreCase("abc")
"abc".toIgnoreCaseRule()
```

## Regular Expression (Regex)

The regular expression rule consumes a string that matches a given regular expression.
See the [java.util.regex.Pattern](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/regex/Pattern.html) documentation for detail.
It is created by calling the `regex` function or by calling the `String::toRegexRule` extension function.

```kotlin
regex("[abc]{3}")
"[abc]{3}".toRegexRule()
```

## Strings

The strings rule consumes one string from a collection of strings. It is created by calling one of the overloaded `strings` functions.

```kotlin
strings(listOf("abc", "def", "xyz"))
strings("abc", "def", "xyz")
```

## Strings Ignore Case

The strings ignore case rule consumes one string from a collection of strings, ignoring the case of each individual character. It is created by calling one of the overloaded `stringsIgnoreCase` functions.

```kotlin
stringsIgnoreCase(listOf("abc", "def", "xyz"))
stringsIgnoreCase("abc", "def", "xyz")
```

## ASCII

The ASCII rule consumes one ASCII character. It is created by calling the `ascii` function.

```kotlin
ascii()
```

## Basic Multilingual Plane (BMP)

The BMP rule consumes one BMP character. See [Plane (Unicode)](https://en.wikipedia.org/wiki/Plane_(Unicode)) for detail. It is created by calling the `bmp` function.

```kotlin
bmp()
```

## Digit

The digit rule consumes one digit character. It is created by calling the `digit` function.

```kotlin
digit()
```

## Java Identifier Start

The Java identifier start rule consumes one character which is valid to be the first character of a Java identifier.
See [java.util.Character::isJavaIdentifierPart(int)](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Character.html#isJavaIdentifierPart(int)) for detail.
It is created by calling the `javaIdentifierStart` function.

```kotlin
javaIdentifierStart()
```

## Java Identifier Part

The Java identifier part rule consumes one character which is valid to be part of a Java identifier, other than the first character.
See [java.util.Character::isJavaIdentifierPart(int)](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Character.html#isJavaIdentifierPart(int)) for detail.
It is created by calling the `javaIdentifierPart` function.

```kotlin
javaIdentifierPart()
```

## Legal

The legal rule consumes one legal Unicode code point. It is created by calling the `legal` function.

```kotlin
legal()
```

## Letter

The letter rule consumes one letter character. It is created by calling the `letter` function.

```kotlin
letter()
```

## Letter or Digit

The letter or digit rule consumes one letter or one digit character. It is created by calling the `letterOrDigit` function.

```kotlin
letterOrDigit()
```

## Printable

The printable rule consumes one printable character. It is created by calling the `printable` function.

```kotlin
printable()
```

## Space Character

The space character rule consumes one space character. It is created by calling the `spaceChar` function.

```kotlin
spaceChar()
```

## Whitespace

The whitespace rule consumes one whitespace character. It is created by calling the `whitespace` function.

```kotlin
whitespace()
```

## Carriage Return

The carriage return rule consumes the `\r` character. It is created by calling the `cr` function.

```kotlin
cr()
```

## Line Feed

The line feed rule exactly consumes the `\n` character. It is created by calling the `lf` function.

```kotlin
lf()
```

## Carriage Return Line Feed

The carriage return line feed rule consumes the `\r` character followed by the `\n` character. It is created by calling the `crlf` function.

```kotlin
crlf()
```

# Action Rules

## Action

The action rule runs an arbitrary code block and succeeds if that block returns `true`, otherwise it fails.
It is also possible to create a skippable action, which will not run its code block if it is part (child) of a test rule.
An action rule may be created by calling the `action` or `skippableAction` function, or by calling the `((RuleContext<T>) -> Boolean)::toActionRule` or `Action::toRule` extension function.

```kotlin
action { ctx -> doSomething() }
skippableAction { ctx -> doSomething() }
{ ctx: RuleContext<T> -> doSomething() }.toActionRule(skippable)
Action<T> { ctx -> doSomething() }.toRule(skippable)
```

### Action helper functions

#### Pop

Pops an element from the parser stack.

```kotlin
val value = pop(ctx)
val value = pop(3, ctx)
```

#### Poke

Pokes (replaces) an element on the parser stack.

```kotlin
val oldValue = poke(ctx, newValue)
val oldValue = poke(3, ctx, newValue)
```

#### Peek

Peek an element from the parser stack (without removing it).

```kotlin
val value = peek(ctx)
val value = peek(3, ctx)
```

## Command

The command rule is a special action rule that always succeeds no matter what its code block returns.
A command rule may be created by calling the `command` or `skippableCommand` function, or by calling the `((RuleContext<T>) -> Unit)::toCommandRule` or `Command::toRule` extension function.

```kotlin
command { ctx -> doSomething() }
skippableCommand { ctx -> doSomething() }
{ ctx: RuleContext<T> -> doSomething() }.toCommandRule(skippable)
Command<T> { ctx -> doSomething() }.toRule(skippable)
```

## Post

The post rule is a special command that posts an event (i.e. an object of type `Any`) to the event bus.
A post rule may be created by calling one of the overloaded `post` functions.

```kotlin
post("event")
post { ctx -> "event" }
```

Note that it is possible to specify the event directly (i.e. the event is created at grammar compile-time) or to specify a supplier function that returns the event while the post rule is running (i.e. the event is created at parser run-time). 

## Pop

The pop rule is a special command that pops an element from the parser stack.
A pop rule may be created by calling one of the overloaded `pop` functions.

```kotlin
pop()
pop(3)
```

## Poke

The poke rule is a special command that pokes (replaces) an element on the parser stack.
A poke rule may be created by calling one of the overloaded `poke` functions.

```kotlin
poke("value")
poke(3, "value")
poke { ctx -> "value" }
poke(3) { ctx -> "value" }
```

Note that it is possible to specify the replacement element directly (i.e. the element is created at grammar compile-time) or to specify a supplier function that returns the replacement element while the poke rule is running (i.e. the element is created at parser run-time). 

## Push

The push rule is a special command that pushes an element on the parser stack.
A push rule may be created by calling one of the overloaded `push` functions.

```kotlin
push("value")
push(3, "value")
push { ctx -> "value" }
push(3) { ctx -> "value" }
```

Note that it is possible to specify the element directly (i.e. the element is created at grammar compile-time) or to specify a supplier function that returns the element while the poke rule is running (i.e. the element is created at parser run-time). 

## Dup

The dup rule is a special command that duplicates the element that is on top of the parser stack.
A dup rule may be created by calling the `dup` function.

```kotlin
dup()
```

## Swap

The swap rule is a special command that swaps the two elements that are on top of the parser stack.
A swap rule may be created by calling the `swap` function.

```kotlin
swap()
```