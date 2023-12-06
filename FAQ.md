Frequently Asked Questions
==========================
- [Why am I getting an error that the unchecked method is ambigous](#i-am-getting-an-error-that-the-unchecked-method-is-ambigous)

### Why am I getting an error that the unchecked method is ambigous?

This error can occur when you are using multiple unchecked methods with static imports. The root cause of this error is Java's type erasure because the compiler cannot infer generic arguments at runtime. The easiest solution is to remove the static import.

For example we can change ```Stream.of(...).map(unchecked(URL::new))``` to ```Stream.of(...).map(CheckedFunction.unchecked(URL::new))```.