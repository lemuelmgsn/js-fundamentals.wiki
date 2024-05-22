## Converting string to number

In some scenarios (explained below), you'd like to convert from a string to a number. For that, you'd have to use the `Number.parseInt()` method.

```Here's an example:

let str = "42";
Number.parseInt(str, 10); //42
```

***

If you forget to convert a string to a number, you will see that the intended addition is behaving like concatenation:

```
let a = 10;
let b = "20"; // we forgot to convert it to a number
a + b; // "1020" (concatenation instead of sum)
```

***

The `Number.parseInt()` method will try to convert the string it receives into a number. As you can see below, it most often works when the string starts with a number and ends with non-numeric values:

```
Number.parseInt("123abc", 10); // 123
Number.parseInt("5 meters", 10); // 5
```