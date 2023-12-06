WARNING
=======
Unchecked Java circumvents Java's exception handling mechanisms and can lead to horrible, often _very hard to debug_ errors, when misused.

In the words of [Brian Goetz](https://stackoverflow.com/questions/19757300/java-8-lambda-streams-filter-by-method-with-exception#comment54437053_19757456) (Java Language Architect):

> [!Warning]
> Just because you don’t like the rules, doesn’t mean its a good idea to take the law into your own hands. Your advice is irresponsible because it places the convenience of the code writer over the far more important considerations of transparency and maintainability of the program.

How to use Unchecked Java safely
================================
First, and I can't believe I am saying this, if you are wondering whether you should use Unchecked Java, you are probably **safer off without it**.

If you are going to use it, you have to ensure that the caller **will catch all possible checked exceptions** that you are circumventing with Unchecked Java.

Consider this method which calculates the total size of a list of files:

```Java
public static long getSize(final List<Path> files) {

    final long size = files.stream().mapToLong(file -> {
        try {
            return Files.size(file);
        } catch (final IOException cause) {
            throw new RuntimeException("Unable to get file size of " + file, cause);
        }
    }).sum();

    return size;
}
```

Notice that you have no choice but to rethrow the `IOException` wrapped in a `RuntimeException` because the underlying `ToLongFunction` interface does not throw checked exceptions.

With Unchecked Java we can make our code much more readable:

```Java
public static long getSize(final List<Path> files) { // does not throw any checked exceptions
    return files.stream().mapToLong(evalUnchecked(Files::size)).sum();
}
```

Don't forget to ```import static software.leonov.common.util.function.CheckedToLongFunction.evalUnchecked;```

But what you don't realize is that you just put the users of your API (and the JVM) in an impossible position. The signature of the `getSize` method does not include an `IOException`. There is no reason for the caller to assume or prepare for the possibility that an I/O error of some sort can occur. This can be easily remedied by adding a throws clause to our method:

```Java
public static long getSize(final List<Path> files) throws IOException { // fixed
    return files.stream().mapToLong(evalUnchecked(Files::size)).sum();
}
```

Of course, it's always safe to throw a parent exception:

```Java
public static long getSize(final List<Path> files) throws Exception { // throws Exception instead of IOException
    return files.stream().mapToLong(evalUnchecked(Files::size)).sum();
}
```

Unchecked Java and code smell
=============================
Most APIs and libraries attempt to prevent their users from shooting themselves in the foot. But in certain cases it can be argued that Unchecked Java promotes certain types of bad code.

At this point you might be telling yourself in the above example, even if you include the throws clause (which you always should), there is nothing for the caller to do, other than maybe log the error. But suppose you are writing a method which saves the results of an SQL select query to a file. It would be your responsibility to close all the I/O streams and resources (`Connection`s, `Statement`s, `ResultSet`s, etc...) before the method returns. But a naïve user may decide to _abuse_ Unchecked Java and simply propagate all checked exceptions as if they were unchecked. Even if the method signature contains a proper throws clause, such code would be risky and problematic.

When to use Unchecked Java?
===========================
If you are an experienced Java developer I hope you are beginning to see that correctly using Unchecked Java can lead to a substantial reduction of boiler plate code while significantly enhancing readability.

I recently used Unchecked Java while writing long running tasks involving a dynamic (not known until runtime) number of I/O operations submitted to a `ThreadPoolExecutor`. Remember that you are guaranteed that any possible errors which occur in a `Runnable` or `Callable` task will be stored in the returned `Future` object.

With Unchecked Java I was able to significantly reduce the number of nested try/catch blocks and remove the surplus stacktraces resulting from wrapping `IOException`s in `RuntimeException`s.