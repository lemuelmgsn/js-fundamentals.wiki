## Chapter Recap

* Convert from a number to a string: value.toString()
* NaN stands for Not a Number
* NaN is often a sign of a bug.
* Convert from string to number Number.parseInt(value, 10).
* Number.parseInt() is the name of the function you're calling.
* 10 is the radix which you should specify.
* Make sure to always specify the radix to avoid unpleasant surprises.
* The remainder operator (%) returns the division remainder between 2 numbers.

***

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

***
## Number methods

While there are some other methods you could call on numbers, they are not very commonly used. What is commonly used, however, is the Math object which contains methods such as min(), max(), round(), etc.

Here are some examples:

1. Rond alles normaal af
2. Rond alles naar beneden af
3. Rond alles naar boven af


```
1.
Math.round(2.1); // 2
Math.round(2.6); // 3
Math.round(2.5); // 3

2.
Math.floor(2.1); // 2
Math.floor(2.6); // 2
Math.floor(2.5); // 2

3.
Math.ceil(2.1); // 3
Math.ceil(2.6); // 3
Math.ceil(2.5); // 3
```
