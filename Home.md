# Features


* Literals
  * `"abc"`
  * `` `x={expr}` `` `` sql`select * from users where id = {id}` ``
  * `1` `1.0`
* Binary operators
  * `a + b`
* Unary operators
  * `-x`
* Functions
  * `(x1: T1, x2): (A => B) => expr`
  * `(x, ..rest) => expr`
* Let
  * `let a = 1`
* Type ⇔ Value
  * `typeof expr`
  * `valueof Type`
