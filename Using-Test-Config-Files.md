## ConfigLoader Class

* You can create a config loader like so

        Configuration config = new ConfigLoader<>(Configuration.class, "configFile.yaml").getTestConfig();
        
* The Configuration class might look something like this

```
public class TestConfiguration {

    private String foo;
    private String bar;

    public String getFoo() {
        return foo;
    }

    public void setFoo(String foo) {
        this.foo = foo;
    }

    public String getBar() {
        return bar;
    }

    public void setBar(String bar) {
        this.bar = bar;
    }
}
```

* As well as values the yaml file can contain environment variables. You can specify a default value if the lookup fails.

        foo: ${fooEnvVar}
        bar: ${barEnvVar:-defaultBarValue}