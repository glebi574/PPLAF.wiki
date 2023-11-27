`content/fmath.lua` defines `pplaf.fmath` with functions from `pewpew.fmath` and some missing functions.  
* [abs(*fx* `a`)](https://github.com/glebi574/PPLAF/wiki/fmath#fx-absfx-a)  
* [floor(*fx* `a`)](https://github.com/glebi574/PPLAF/wiki/fmath#fx-floorfx-a)  
* [ceil(*fx* `a`)](https://github.com/glebi574/PPLAF/wiki/fmath#fx-ceilfx-a)  
* [round(*fx* `a`)](https://github.com/glebi574/PPLAF/wiki/fmath#fx-roundfx-a)  
* [fraction(*fx* `a`)](https://github.com/glebi574/PPLAF/wiki/fmath#fx-fractionfx-a)  
* [random(*fx* `a`, *fx* `b`)](https://github.com/glebi574/PPLAF/wiki/fmath#fx-randomfx-a-fx-b)  
* [sqrt(*fx* `a`)](https://github.com/glebi574/PPLAF/wiki/fmath#fx-sqrtfx-a)  
* [sincos(*fx* `angle`)](https://github.com/glebi574/PPLAF/wiki/fmath#fx-fx-sincosfx-angle)  
* [atan2(*fx* `y`, *fx* `x`)](https://github.com/glebi574/PPLAF/wiki/fmath#fx-atan2fx-y-fx-x)  
* [to_int(*fx* `a`)](https://github.com/glebi574/PPLAF/wiki/fmath#int-to_intfx-a)  
* [to_number(*fx* `a`)](https://github.com/glebi574/PPLAF/wiki/fmath#float-to_numberfx-a)  
* [to_fx(*float* `a`)](https://github.com/glebi574/PPLAF/wiki/fmath#fx-to_fxfloat-a)  
* [length(*fx* `dx`, *fx* `dy`)](https://github.com/glebi574/PPLAF/wiki/fmath#fx-lengthfx-dx-fx-dy)  
* [length(*fx* `x1`, *fx* `y1`, *fx* `x2`, *fx* `y2`)](https://github.com/glebi574/PPLAF/wiki/fmath#fx-lengthfx-dx-fx-dy)  
* [sqlen(*fx* `dx`, *fx* `dy`)](https://github.com/glebi574/PPLAF/wiki/fmath#fx-sqlenfx-dx-fx-dy)  
* [sqlen(*fx* `x1`, *fx* `y1`, *fx* `x2`, *fx* `y2`)](https://github.com/glebi574/PPLAF/wiki/fmath#fx-sqlenfx-x1-fx-y1-fx-x2-fx-y2)  
## Functions
### *fx* abs(*fx* `a`)
Returns absolute value of fx number.
```lua
pplaf.fmath.abs(-3.2048fx)
```
### *fx* floor(*fx* `a`)
Returns fx number, rounded to largest integer fx, smaller than it.
```lua
pplaf.fmath.floor(-3.2048fx)
```
### *fx* ceil(*fx* `a`)
Returns fx number, rounded to smallest integer fx, bigger than it.
```lua
pplaf.fmath.ceil(-3.2048fx)
```
### *fx* round(*fx* `a`)
Returns rounded fx number.
```lua
pplaf.fmath.round(-3.2048fx)
```
### *fx* fraction(*fx* `a`)
Returns fraction part of fx number.
```lua
pplaf.fmath.fraction(-3.2048fx)
```
### *fx* random(*fx* `a`, *fx* `b`)
Returns random fx number in the range [`a`; `b`]. Redefine of `fmath.random_fixedpoint()`
```lua
pplaf.fmath.random(0fx, 10fx)
```
### *fx* sqrt(*fx* `a`)
Returns square root of fx number. Redefine of `fmath.sqrt()`
```lua
pplaf.fmath.sqrt(5.2048fx)
```
### *fx*, *fx* sincos(*fx* `angle`)
Returns sine and cosine of `angle`. Redefine of `fmath.sincos()`
```lua
pplaf.fmath.sincos(1.2048fx)
```
### *fx* atan2(*fx* `y`, *fx* `x`)
Returns arctangent2 of y / x. Redefine of `fmath.atan2()`
```lua
pplaf.fmath.atan2(1fx, 2fx)
```
### *int* to_int(*fx* `a`)
Transforms fx number to number and returns its integer part. Redefine of `fmath.to_int()`
```lua
pplaf.fmath.to_int(1.2048fx)
```
### *float* to_number(*fx* `a`)
Transforms fx number to number and returns it.
```lua
pplaf.fmath.to_number(1.2048fx)
```
### *fx* to_fx(*float* `a`)
Transforms number to fx number and returns it.
```lua
pplaf.fmath.to_fx(1.5)
```
### *fx* length(*fx* `dx`, *fx* `dy`)
### *fx* length(*fx* `x1`, *fx* `y1`, *fx* `x2`, *fx* `y2`)
Returns length of vector, defined as {`dx`; `dy`} or as coordinates of it's start and end: (`x1`; `y1`), (`x2`; `y2`).
```lua
pplaf.fmath.length(1fx, 1fx)
pplaf.fmath.length(1fx, 2fx, 5fx, 7fx)
```
### *fx* sqlen(*fx* `dx`, *fx* `dy`)
### *fx* sqlen(*fx* `x1`, *fx* `y1`, *fx* `x2`, *fx* `y2`)
Returns squared length of vector, defined as {`dx`; `dy`} or as coordinates of it's start and end: (`x1`; `y1`), (`x2`; `y2`).
```lua
pplaf.fmath.sqlen(1fx, 1fx)
pplaf.fmath.sqlen(1fx, 2fx, 5fx, 7fx)
```