# Features

* Literals
  * `"abc"`
  * `` `x={expr}` `` `` sql`select * from users where id = {id}` ``
  * `1` `1.0`
  * `{..o, a: 1, [e]: 99}`
  * `[1, ..xs, 3]`
  * `class A<T>(x: T, pub n: Int) <: Object { .f(x) = this.n + x;  }` `new A(123)`
* Get/Set
  * Index: `arr[0]` `arr[1] = 10` `arr[2] += 3`
  * Property: `obj.key` `obj.[key]` `obj.key = v`
* Binary operators
  * `a + b`
* Unary operators
  * `-x`
* Functions
  * `<T>(x1: T1, x2, ..rest): (A => B) => expr`
  * `()* => { yield expr; yield* expr; break expr; expr}`
  * `_ + 1`
  * `_1 + _1
* Apply
  * `f(a, b, c)`
  * this binding: `o[k](x)` `o.k(x)` `o |> f(x)`
* Let
  * `let a = 1`(shadows previous name)
  * `let mut a =1`
  * `let rec a = () => a`
  * `let $PATTERN = expr`
* Pattern match
* Enum
* Type class
* Block
  * `{ e1; e2 }`
* Type
  * `type T = Int`
  * `123` `{a: Int}` `Int[]` `[Int, String]`
  * `` type ItemTypeOf<T> = T match { List<?Item> => Item, U => fail(`{U} not supported`)} ``
  * `if T == Bool { T } else { U }`
  * `T | U` `T & U`
* Type ⇔ Value
  * `typeof expr`
  * `let t: Type = valueof Type`
* Std types
  * `Iterator<T>`