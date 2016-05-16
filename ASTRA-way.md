[ASTRA](http://astralanguage.com/wordpress/) is another Multi-Agent framework. It provides AgentSpeak-like DSL.

```
agent Hello {
    module Console console;

    initial !init();
 
    rule +!init() {
        console.println("hello world");
    }
}
```
