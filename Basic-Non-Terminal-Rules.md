# Ordered Sequence

The sequence rule calls all its child rules in the order they were passed to the sequence rule. It is successful if all child rules are successful. If at least one child rule fails, the sequence rule fails. A sequence rule with no child rules always succeeds.
A sequence rule may be constructed by calling one of the overloaded `sequence` functions, the infix function `Rule::and` or the operator function `Rule::plus`.
```Kotlin
sequence(rule1, rule2, rule3)
sequence(listOf((rule1, rule2, rule3))
rule1 and rule2 and rule3
rule1 + rule2 + rule3
```
Note that both the `and` function and the `plus` function can generate only a sequence rule with exactly two child rules, namely with its left and its right operands. This means for example `rule1 and rule2 and rule3` is equivalent to `sequence(sequence(rule1, rule2), rule3)`.

# Ordered Choice

The choice rule calls its child rules one by one until one child rule succeeds. This means that if a choice rule has multiple child rules that are successful, then the first successful rule is chosen. Only if all child rules fail, the choice rule fails. A choice rule without any child rules always succeeds.
A choice rule may be constructed by calling one of the overloaded `Rule::choice` functions, or the infix function `Rule::or`.

```Kotlin
choice(rule1, rule2, rule3)
choice(listOf((rule1, rule2, rule3))
rule1 or rule2 or rule3
```
Note that `or` function can generate only a choice rule with exactly two child rules, namely with its left and its right operand. This means for example `rule1 or rule2 or rule3` is equivalent to `choice(choice(rule1, rule2), rule3)`.

# Optional

The optional rule has exactly one child rule. Regardless of whether the child rule succeeds or fails, in both cases the optional rule succeeds.
An optional rule may be created using the `optional` function or alternatively using the range `0..1` or `max(1)` in conjunction with the operator function `Intrange::times` respectively `UnboundedRange::times`.

```Kotlin
optional(rule)
(0..1) * rule
max(1) * rule
```

# Zero or More

The zero-or-more rule has exactly one child rule. It tries to apply its child rule repeatedly until it fails. However, it does not matter how many times the child rule was finally executed, in all cases the zero-or-more rule is successful.
A zero-or-more rule may be created using the `zeroOrMore` function or alternatively using the unbounded range `min(0)` in conjunction with the operator function `times`.

```Kotlin
zeroOrMore(rule)
min(0) * rule
```

# One or More

The one-or-more rule has exactly one child rule. It tries to apply its child rule repeatedly until it fails. However, the one-or-more rule succeeds if its child rule could be successfully executed at least one time.
A one-or-more rule may be created using the `oneOrMore` function or alternatively using the unbounded range `min(1)` in conjunction with the operator function `times`.

```Kotlin
oneOrMore(rule)
min(1) * rule
```

# Test (aka And-Predicate)

The test rule has exactly one child rule. It invokes that child rule, and succeeds if the child rule succeeds and fails if the child rule fails. In both cases the test rule never consumes any input, i.e. after the child rule has been executed the parser context is reset to its prior state.
A test rule may be created using the `test` function or alternatively by calling the extension function `Rule::toTest` on a rule object.

```Kotlin
test(rule)
rule.toTest()
```

# Test Not (aka Not-Predicate)

The test-not rule has exactly one child rule. It invokes that child rule, and succeeds if the child rule fails and fails if the child rule succeeds. In both cases the test-not rule never consumes any input, i.e. after the child rule has been executed the parser context is reset to its prior state.
A test-not rule may be createdeusing the `testNot` function or alternatively by calling the extension function `Rule::toTestNot` on a rule object.

```Kotlin
testNot(rule)
rule.toTestNot()
```