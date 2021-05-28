# Repeat

The repeat rule executes its child rule repeatedly. It is successful if the number of repeats is between a given minimum and maximum (inclusive).
A repeat rule may be constructed by calling one of the overloaded `repeat` functions, or by using one of the operator functions `Int::times`, `IntRange::times` or `UnboundedRange::times`. Note that `UnboundedRange` is a type defined by Grampa, which unlike IntRange does not need to have an upper bound, and therefore can be unbounded. An instance of it can be created by calling one of the helper functions `min`, `max` or `range`.

```Kotlin
repeat(rule, n = 3)
repeat(rule, min = 3, max = 5)
3 * rule
(3..5) * rule
min(3) * rule // max is unbounded
max(5) * rule // min is 0
range(min = 3, max = 5) * rule
range(min = 3) * rule // unbounded
```

# Conditional

```Kotlin
conditional({ ctx -> booleanExpression }, thenRule, elseRule)
conditional({ ctx -> booleanExpression }, thenRule)
```

# Action

```Kotlin
action { ctx -> doSomething() }
skippableAction { ctx -> doSomething() }
{ ctx: RuleContext<T> -> doSomething() }.toActionRule(skippable)
Action<T> { ctx -> doSomething() }.toRule(skippable)
```

# Command

```Kotlin
command { ctx -> doSomething() }
skippableCommand { ctx -> doSomething() }
{ ctx: RuleContext<T> -> doSomething() }.toCommandRule(skippable)
Command<T> { ctx -> doSomething() }.toRule(skippable)
```