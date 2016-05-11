## ASTRA way

[ASTRA](http://astralanguage.com/wordpress/) is another Multi-agent framework. It provide agentspeak-like DSL.

```
agent Hello {
    module Console console;

    initial !init();
 
    rule +!init() {
        console.println("hello world");
    }
}
```
