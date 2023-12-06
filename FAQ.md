Frequently Asked Questions
==========================
- [Why am I getting an error that the unchecked method is ambigous](#i-am-getting-an-error-that-the-unchecked-method-is-ambigous)
- [Why are you handling all Exceptions instead of all Throwables?](#why-are-you-handling-all-exceptions-instead-of-all-throwables)

### Why am I getting an error that the unchecked method is ambigous?

This error can occur when you are using multiple unchecked methods with static imports. The root cause of this error is Java's type erasure because the compiler cannot infer generic arguments at runtime. The easiest solution is to remove the static import.

For example we can change ```Stream.of(...).map(unchecked(URL::new))``` to ```Stream.of(...).map(CheckedFunction.unchecked(URL::new))```.

### Why are you handling all Exceptions instead of all Throwables?

I considered that before. I have never seen code that actually throws an instance of `Throwable` instead of `Exception` or `Error`. But I am willing to entertain the possibility that Unchecked Java should uniformly handle `Throwable`s instead of `Exception`s.