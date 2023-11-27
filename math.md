`content/math.lua` defines `pplaf.math` with some of the removed math functions.  
* [abs(*float* `a`)](https://github.com/glebi574/PPLAF/wiki/math#float-absfloat-a)
* [floor(*float* `a`)](https://github.com/glebi574/PPLAF/wiki/math#int-floorfloat-a)
* [ceil(*float* `a`)](https://github.com/glebi574/PPLAF/wiki/math#int-ceilfloat-a)
* [round(*float* `a`)](https://github.com/glebi574/PPLAF/wiki/math#int-roundfloat-a)
* [fraction(*float* `a`)](https://github.com/glebi574/PPLAF/wiki/math#float-fractionfloat-a)
* [random(*int* `a`, *int* `b`)](https://github.com/glebi574/PPLAF/wiki/math#int-randomint-a-int-b)
* [sqrt(*float* `a`)](https://github.com/glebi574/PPLAF/wiki/math#float-sqrtfloat-a)
* [length(*float* `dx`, *float* `dy`)](https://github.com/glebi574/PPLAF/wiki/math#float-lengthfloat-dx-float-dy)
* [length(*float* `x1`, *float* `y1`, *float* `x2`, *float* `y2`)](https://github.com/glebi574/PPLAF/wiki/math#float-lengthfloat-x1-float-y1-float-x2-float-y2)
* [sqlen(*float* `dx`, *float* `dy`)](https://github.com/glebi574/PPLAF/wiki/math#float-sqlenfloat-dx-float-dy)
* [sqlen(*float* `x1`, *float* `y1`, *float* `x2`, *float* `y2`)](https://github.com/glebi574/PPLAF/wiki/math#float-sqlenfloat-x1-float-y1-float-x2-float-y2)
## Functions
### *float* abs(*float* `a`)
Returns absolute value of number.
```lua
pplaf.math.abs(-3.5)
```
### *int* floor(*float* `a`)
Returns number, rounded to largest integer number, smaller than it.
```lua
pplaf.math.floor(-3.5)
```
### *int* ceil(*float* `a`)
Returns number, rounded to smallest integer number, bigger than it.
```lua
pplaf.math.ceil(-3.5)
```
### *int* round(*float* `a`)
Returns rounded number.
```lua
pplaf.math.round(-3.5)
```
### *float* fraction(*float* `a`)
Returns fraction part of the number.
```lua
pplaf.math.fraction(-3.5)
```
### *int* random(*int* `a`, *int* `b`)
Returns random number in the range [`a`; `b`]. Redefine of `fmath.random_int()`
```lua
pplaf.math.random(0, 10)
```
### *float* sqrt(*float* `a`)
Returns square root of number.
```lua
pplaf.math.sqrt(5.5)
```
### *float* length(*float* `dx`, *float* `dy`)
### *float* length(*float* `x1`, *float* `y1`, *float* `x2`, *float* `y2`)
Returns length of vector, defined as {`dx`; `dy`} or as coordinates of it's start and end: (`x1`; `y1`), (`x2`; `y2`).
```lua
pplaf.math.length(1, 1)
pplaf.math.length(1, 2, 5, 7)
```
### *float* sqlen(*float* `dx`, *float* `dy`)
### *float* sqlen(*float* `x1`, *float* `y1`, *float* `x2`, *float* `y2`)
Returns squared length of vector, defined as {`dx`; `dy`} or as coordinates of it's start and end: (`x1`; `y1`), (`x2`; `y2`).
```lua
pplaf.math.sqlen(1, 1)
pplaf.math.sqlen(1, 2, 5, 7)
```