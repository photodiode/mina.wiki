**`[ WORK IN PROGRESS ]`**

Functions are declared using the `fn` keyword followed by an optional type to attach the function to. Then comes the familiar function name and after that the parameters inside parenthesis. At the end, just before the function body, is the return value, if there is one.

```mina
fn name(type var_a, type var_b) type { code }
fn (type mut var).name(type var_a) { code }
```

> The reason for starting a function declaration with the keyword `fn` and not the return type as with variables is because I want to differentiate them.
> Not all functions return something, so having to use `void` seems weird. Writing the return type after the function name and parameters makes more sense since it's what a function does last.


#### Function with parameters but without return value
```mina
fn no_return(str greeting) {
        fmt.println(greeting);
}
```

#### Function with return value and no parameters
```mina
fn returning() int {
        return 42;
}
```

#### Function added to a user defined struct or union type
```mina
union v3f {
	struct { f64 x, y, z };
	f64[3];
};

fn (v3f mut vec).mulf(f64 value) {
	vec.x *= value;
	vec.y *= value;
	vec.z *= value;
}

fn (v3f v0).add(v3f v1) v3f {
	return v3f{
		v0.x + v1.x,
		v0.y + v1.y,
		v0.z + v1.z
	};
}

fn main() {
	v3f point = {1, 0, 0};
	point.mulf(2);
	point = point.add(v3f{0, 3, 0});

	fmt.println("{}: {}", point.x:name, point.x);   // point.x: 2
	fmt.println("{}: {}", point.y:name, point.y);   // point.y: 3
}
```
> `fn v3f.mulf(f64 v) { this.x *= v; etc... }` could also work, but I don't much like the sudden appearance of a variable you didn't create yourself. Also how would you know if it's mutable or not.