**`[ WORK IN PROGRESS ]`**

Variables are declared the same way as in C: `type name = value;`    
There is no special keyword like 'var' or 'let' because what type a variable is should be in focus.
> In some cases the ype isn't really relevant, like in file io where doing `let file = open("somefile.txt");` would be more convenient than looking up what the special file variable type is called e.g. `file_t file = open("somefile.txt");` but starting with the type in a declaration just seems so much more tidy to me, and makes it very clear what the code does.

Variables are immutable by default.    
To make a variable mutable use the `mut` keyword: `i32 mut var = 42;`
> Only one thread can own and change a variable at one time. Sending a mutable variable to another function within the same thread doesn't really transfer any ownership as nothing will happen in the calling function until the called function returns.
> This is of course different when spawning functions in new threads. More on that later. Still thinking


## Scalar Types
| Size         | Signed Integer | Unsigned Integer | Floating Point | Character |
| ------------ | -------------- | ---------------- | -------------- | --------- |
| 8-bit        | `i8`           | `u8`             | `f8`           | `c8`      |
| 16-bit       | `i16`          | `u16`            | `f16`          | `c16`     |
| 32-bit       | `i32`          | `u32`            | `f32`          | `c32`     |
| 64-bit       | `i64`          | `u64`            | `f64`          |
| 128-bit      | `i128`         | `u128`           |
| Architecture | `ixx`          | `uxx`            | `fxx`          |

> Not sure about a native float alternative

Examples of declaring variables:

```mina
i32 integer   = 42;
f64 floating  = 3.1415;
uxx unsigned  = 127;	// unsigned integer with the same size as the architecture
c8  character = 'A';	// can hold all ascii characters
c32 character = 'あ';	// can hold any unicode character
```

### Boolean Type
The boolean type `bool` can only be the values `true` and `false`, which can also be defined using `0` and `1`

```mina
bool var_a = true; // 1
bool var_b = 0;    // false
```

## Arrays
Arrays are static, stack allocated collections of scalar variables
```mina
i16 array_a[]    = [10, 20, 30];  // length 3, all set
f64 array_b[5];                   // length 5, all 0
i32 array_c[10]  = [1, 2];        // length 10, first two set, rest 0
u8  array_d[128] = [127...];      // length 128, set all to 127

c8  str_array[1, 10];               // initial length of 1, but has allocated and can be expanded to 10
c8  str_array[]  = "Hello!";
```
You can get information about an array using the [[attribute handles|Attribute Handles]]
```mina
array_a:len     // length: 3 entries
array_a:size    // total size: 6 bytes
array_a[0]:size // entry size: 2 bytes
```
> If the size/length/etc can't be determined at compile time an invisible variable will be made to store it


## Heap Memory
Heap allocation (dynamic array) is done the same way as a static array, but with the use of the `heap` keyword.

```mina
i16 heap memory_a[10];			// allocates memory at runtime of size 10 * `i16`
f32 heap memory_b[1, 20];		// allocates memory at runtime of size 20 * `f32`, with current length set to 1
u8  heap memory_c[size_var] = [255...];	// allocates memory at runtime of size 'size_var' and sets it to 255

c16 heap string = "こんにちは！";		// allocates memory at runtime for a c16 string of the same size as the literal

// unsafe
unsafe b8_sprite heap sprite_memory[1024] = 0xFE78A2; // points to memory location specified and maps it as a dynamic array of type 'b8_sprite' with a length of 1024
```
Being dynamic the allocations can be resized, probably using something like `array.resize(new_size);`

You can get information about a heap allocation using the [[attribute handles|Attribute Handles]]


### Strings
The string type `str` is an alias for `c32 heap`
```mina
str string = "Hello";
string.append(", World!");
```
> As you can see I am wondering about built in operations for heap arrays and such.


## Pointers
```mina
unsafe u8 mut ref uart[8]    = 0x100000000;
unsafe u8 mut ref heap[4096] = 0x80007A000;

       u32 a = 56;
       u32 ref b = a:ref; // b points to a
unsafe u32 ref c = a;     // address of c is 56

unsafe b:ref = a;         // address of b is set to 56
       b:ref = c:ref;     // b is set to point to a;
```

```mina
fn test(i32 mut ref value) {

	value = 42;
}

fn main() {

	i32 mut number = 15;

	test(number:ref);
	// 'number' is now 42 here
}
```


## Structs and Unions
Nothing much fancy going on here
> Though I would like to be able to union in an anonymous array...
```mina
union v2f {
	struct { f64 x, y; };
	struct { f64 u, v; };
	struct { f64 w, h; };
	f64[2]; // anonymous array
};

v2f point = {16, 42};

point.x           // 16
point.v           // 42
point[1]          // 42

point.h:offset    // 8 bytes (size of f64)
point:align       // 8 bytes (size of f64)
v2f:size          // 16 bytes
```

Bit fields should also be possible
```mina
struct bitmap {
	u32:4	width;		// 8, 16, 24 ... 128 px
	u32:4	height;		// 8, 16, 24 ... 128 px

	u32:2	bpp;		// 1, 2, 4, 8
	u32:2	unused;

	u32:20	data_pos;	// 0 - 1048575 (1024 KiB)
};
```

You can get information about a struct or union using the [[attribute handles|Attribute Handles]]
