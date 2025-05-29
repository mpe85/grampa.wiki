# Grammar

If you have defined a grammar class and created a `Grammar` instance with one of the `createGrammar()` functions, you can use it across multiple threads.
Unless you have used a rule with a code block (like action, command, etc.) which itself is not thread-safe because for example it calls same other non-thread-safe code. In this case, you should create one instance of the grammar per thread.

# Parser

The `Parser` instance that you create using the previously generated `Grammar` is not thread-safe, because it uses a single internal state  that is reset with each `run()` execution.
However, you can call the `Parser`'s `run()` function several times sequentially within the same thread with different inputs.

# Summary

| Instance      | Thread-Safety |
| ------------- | ----------- |
| Grammar       | Reuse across multiple threads, unless you call non-thread-safe code from inside a rule |
| Parser        | Reuse only within same thread |