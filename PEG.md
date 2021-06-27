# Parsing Expression Grammar (PEG)

If you for example take a look at [WikiPedia](https://en.wikipedia.org/wiki/Parsing_expression_grammar), you will find out that a PEG consists of:
1. A finite set N of nonterminal symbols.
2. A finite set Σ of terminal symbols that is disjoint from N.
3. A finite set P of parsing rules.
4. An expression e<sub>S</sub> termed the starting expression.

If you are interested in the theoretical background, I recommend reading the [WikiPedia](https://en.wikipedia.org/wiki/Parsing_expression_grammar) page in detail.

## 1. A finite set N of nonterminal symbols

These symbols correspond to the [Non-Terminal Rules](https://github.com/mpe85/grampa/wiki/Rules#non-terminal-rules) of Grampa.
A characteristic of the associated Grampa rule functions is that they accept one or more other Grampa rule as parameters. 

| PEG operator  | Grampa rule |
| ------------- | ----------- |
| Sequence      | [Ordered Sequence](https://github.com/mpe85/grampa/wiki/Rules#ordered-sequence) |
| Choice        | [Ordered Choice](https://github.com/mpe85/grampa/wiki/Rules#ordered-choice) |
| Zero-or-more  | [Zero or more](https://github.com/mpe85/grampa/wiki/Rules#zero-or-more) |
| One-or-more   | [One or more](https://github.com/mpe85/grampa/wiki/Rules#one-or-more) |
| Optional      | [Optional](https://github.com/mpe85/grampa/wiki/Rules#optional) |
| And-Predicate | [Test](https://github.com/mpe85/grampa/wiki/Rules#test) |
| Not-Predicate | [Test-Not](https://github.com/mpe85/grampa/wiki/Rules#test-not) |

## 2. A finite set Σ of terminal symbols that is disjoint from N

These symbols correspond to the [Terminal Rules](https://github.com/mpe85/grampa/wiki/Rules#terminal-rules) of Grampa.
A characteristic of the associated rule functions is that they do not accept other rules as parameters, i.e. they are parameterless or accept  other parameters (e.g. characters or string).

## 3. A finite set P of parsing rules

Each parsing rule in P has the form *A ← e*:

* *A* is a non-terminal symbol, i.e. in terms of Grampa this is the function name of a non-terminal rule.
* *e* is a parsing expression, i.e. in terms of Grampa this is the function body of a non-terminal rule.

## 4. An expression e<sub>S</sub> termed the starting expression

In Grampa the start expression is provided by the parameterless `start` function that must be implemented by each grammar.