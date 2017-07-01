Declaring JS object.
### the handy way.

``` javascript
 var Car = {
  wheels : 4,
  engines :1,
  seats : 5
};
```
### constructor 

``` javascript
var Car = function() {
  this.wheels = 4;
  this.engines = 1;
  this.seats = 5;
};
```
`var hunday = new Car();
hunday.company="hunday"
`

then you can pass any args to the function.
say I need a custom number of wheels.

