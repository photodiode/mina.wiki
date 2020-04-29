**`[ WORK IN PROGRESS ]`**

You can get information about any variable, type and function by using the attribute handles. There are, if possible, calculated at compile time.

| Handle | Description |
| ------ | ------ |
| [`:type`](#type) | Type of variable or function. `i32`, `f16`, `ptr-c8`, `ptr-void`, etc.. |
| [`:name`](#name) | Returns name of variable, function or type |
| [`:size`](#size) | Size of variable, whole collection or type in bytes |
| [`:len`](#len) | Length (number of entries) of collection (1 for scalar variables) |
| [`:cap`](#cap) | Capacity (number of entries) of collection (1 for scalar variables) |
| [`:align`](#align) | Alignment of struct members in bytes (usually size of biggest type) |
| [`:offset`](#offset) | Offset of member within struct in bytes+bits |
| [`:ref`](#ref) | Returns the address of the variable |


#### :type
```mina
u64 var = 43;

fmt.println(var:type);    // "u64"
if (var:type == u64) /* do something */ ;
```

#### :name
```mina
struct bitmap {
	u16	width, height;
	ptr	data(rgb_t);
};

fn func() { /* code */ }
bitmap image;

fmt.println(func:name);  // "func"
fmt.println(image.width:name);  // "image.width"
```

#### :size
```mina
u64 var = 43;
u16 array[256, 2048];

fmt.println(array:size); // "512" (bytes)
fmt.println(var:size);   // "8" (bytes)
```

#### :len
```mina
u64 var = 43;
u16 array[256, 2048];
str hello = "Hello, World!";

fmt.println(hello:len);  // "13"
fmt.println(array:len);  // "256" (entries)
fmt.println(var:len);    // "1"
```

#### :cap
```mina
u64 var = 43;
u16 array[256, 2048];

fmt.println(array:cap);  // "2048"
fmt.println(var:cap);    // "1"
```

#### :align
```mina
struct bitmap {
	u16	width, height;
	ptr	data(rgb_t);
};

fmt.println(bitmap:align); // "8" (bytes)
```

#### :offset
```mina
bitmap image;
fmt.println(image.data:offset); // "8:0" (bytes:bits)
```

> Should there be more for function parameters and such? That might be pushing it.. or maybe not. I don't know

#### :ref
Returns the address, or reference, of a variable.