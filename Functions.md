**`[ WORK IN PROGRESS ]`**

Functions are declared using the `fnc` keyword followed by an optional type to attach the function to. Then comes the familiar function name and after that the parameters inside parenthesis. At the end, just before the function body, is the return value, if there is one.

```mina
fnc name(type var_a, type var_b) type { code }
fnc (type mut var).name(type var_a) { code }
```

> The reason for starting a function declaration with the keyword `fnc` and not the return type as with variables is because I want to differentiate them.
> Not all functions return something, so having to use `void` seems weird. Writing the return type after the function name and parameters makes more sense since it's what a function does last.

> Why I've gone with `fnc` and not `fn` or `func` is pretty much just because I prefer it to be three letters, like most other keywords and built in types.
> This is an ongoing battle for me, though. I have `struct` and `union`, so why not `func` or `funct`? ...or why aren't the former ones `stc` and `uni`, etc... Its probably best to stick to what most people are already used to. So should I then go with `fn`?

#### Function with parameters but without return value
```mina
fnc no_return(str greeting) {
        fmt.println(greeting);
}
```

#### Function with return value and no parameters
```mina
fnc returning() int {
        return 42;
}
```

#### Function added to a user defined struct or union type
```mina
union v3f {
	struct { f64 x, y, z };
	f64[3];
};

fnc (v3f mut vec).mulf(f64 value) {
	vec.x *= value;
	vec.y *= value;
	vec.z *= value;
}

fnc main() {
	v3f point = {1, 0, 0};
	point.mulf(2);

	fmt.println("{}: {}", point.x:name, point.x);   // point.x: 2
}
```
> `fnc v3f.mulf(f64 v) { this.x *= v; etc... }` could also work, but I don't much like the sudden appearance of a variable you didn't create yourself. Also how would you know if it's mutable or not.

> Another note for this example is the `point.x:name` part. Would that resolve to "point.x" or just "x"? Probably "point.x", right?
