**`[ WORK IN PROGRESS ]`**

You can get information about any variable, type and function by using the attribute handles. These are in most cases calculated at compile time, except for dynamic values that couldn't be determined at compile time.

| Handle | Description |
| ------ | ------ |
| `:type` | Type of variable or function. `i32`, `f16`, `ptr-c8`, `ptr-void`, etc.. |
| `:name` | Returns name of variable, function or type |
| `:size` | Size of variable, whole collection or type in bytes |
| `:len` | Length (number of entries) of collection (1 for scalar variables) |
| `:cap` | Capacity (number of entries) of collection (1 for scalar variables) |
| `:align` | Alignment of struct members in bytes (usually size of biggest type) |
| `:offset` | Offset of member within struct in bytes+bits |

```mina
variable:type  // type of "variable"
func:name      // name of "func"
array:size     // size in bytes of "array" (both stack and heap)
array:len      // number of entries in "array"
string:cap     // number of pre-allocated entries in "string"
vec3:align     // alignment of members in struct type "vec3" in bytes
vec4.z:offset  // offset of member "z" within struct type "vec4" in bytes (+bits if using bit fields)
```
