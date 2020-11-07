During my initial implementation of Javalin MVC, I made the choice to use a `ModelBinder` class. With appropriate caching and optimization, there's little runtime overhead for using this approach. Furthermore, most applications will mostly utilize JSON models which are going to require significantly more runtime reflection to parse than any overhead the model binder will incur.

Some negatives of using a model binder is it always works in terms of objects. If you are binding a primitive, such as a an `int`, there's an unavoidable boxing and unboxing operation which puts the integer on the heap (`Integer`) and then immediately converts it back to an `int`. The overhead is even more exaggerated when binding object fields and setters. Firstly, setting the field or calling the setter must be done reflectively, similar to how JSON parsing works. Secondly, the same boxing/unboxing occurs for each property. This could be avoided partially but it's probably not worth.

Since Javalin MVC is a compile-time annotation processor tool, it makes more sense to try to generate code at compile time. For example, if the route is expecting an `int` like so:

```java
public ActionResult getGreeting(String name, int age) {
    return new ContentResult("Hello, " + name + "! You are " + age + " years old!");
}
```

At compile time I can generate a handful of helper methods:

```java
private static int getInteger(String value) {
    try {
        return Integer.parse(value);
    } catch (NumberFormatException ex) {
        return 0;
    }
}

private static String getHeader(HttpRequest request, String key) {
    return request.getHeader(key);
}

// ... and other value source getters

private static String getValue(HttpRequest request, String key) {
    if (request.hasHeader(key)) {
        return request.getHeader(key);
    } /** Other value source getters **/
    else {
        return null;
    }
}

// ... and then call the controller method
ActionResult result = controller.getGreeting(getValue(request, "name"), getInteger(getValue(request, "age")));
```