Pack contains few complex types to cover serialization/deserialization types.

| Pack type               | C++ analogue             |
| ----------------------- | ------------------------ |
| [Enum](Enum-type)\<T\>  | enum class               |
| ObjectList\<T\>         | std::vector<T>           |
| ValueList\<[BasicType](Basic-types)\> | std::vector<T>           |
| Map\<T\>                | std::map<std::string, T> |
| ValueMap\<[BasicType](Basic-types)\>  | std::map<std::string, T> |
| Node                    | struct                   |
| Variant                 | union                    |
| Value<[BasicType](Basic-types)>       | BasicType               |

All types are inherited from Attrbute class and have methods:
```cpp
bool        compare(const Attribute& other) const // Compare with other attribute, if other is different type, returns false
std::string typeName() const                      // Human readable type name as, map, list, int32_t etc
bool        hasValue() const                      // Means that this field contains not default value
void        clear()                               // Clears the field
```