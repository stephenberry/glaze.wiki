Glaze supports variants for basic types and custom object types. Use `std::variant` as the variant container.

## Basic Types

Basic types, like `std::string` and `double` support writing and reading only if the variant has been populated.

Write example:
```c++
std::variant<double, std::string> d = "not_a_fish";
auto s = glz::write_json(d);
expect(s == R"("not_a_fish")");
```

Read example:
```c++
std::variant<int32_t, double> x = 44;
glz::read_json(x, "33");
expect(std::get<int32_t>(x) == 33);
```

## Objects

Custom object types support reading in uninitialized variants base on a "type" indicator.

The custom type must be named in the `glz::meta` and `"type"` must be the first key listed in the JSON input for the object.

Glaze will automatically write out the `"type"` for objects that are contained in a `std::variant`.

Object example:

```c++
struct var1_t {
   double x{};
};

template <>
struct glz::meta<var1_t>
{
   using T = var1_t;
   static constexpr std::string_view name = "var1_t";
   static constexpr auto value = object("x", &T::x);
};

struct var2_t {
   double y{};
};

template <>
struct glz::meta<var2_t>
{
   using T = var2_t;
   static constexpr std::string_view name = "var2_t";
   static constexpr auto value = object("y", &T::y);
};

struct variant_custom
{
   std::variant<var1_t, var2_t> v{};
};

template <>
struct glz::meta<variant_custom>
{
   using T = variant_custom;
   static constexpr auto value = object("v", &T::v);
};

suite custom_variant_tests = [] {
   "custom_variant_write_tests"_test = [] {
      variant_custom obj{};
      obj.v = var1_t{ 5.5 };
      
      std::string s{};
      
      glz::write_json(obj, s);
      
      expect(s == R"({"v":{"type":"var1_t","x":5.5}})");
   };
   
   "custom_variant_read_tests"_test = [] {
      variant_custom obj{};
      
      glz::read_json(obj, R"({"v": { "type": "var1_t", "x": 5.5 }})");
      
      expect(std::get<var1_t>(obj.v).x == 5.5);
   };
};
```