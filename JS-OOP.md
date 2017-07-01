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

### private props

```java script

var Bike = function() {
// private prop
  var gear;
  
  this.setGear = function(gearNumber){
    gear=gearNumber;
  };
  this.getGear= function(){
    return gear;
  };
};
var myBike = new Bike();

```
then you can pass any args to the function.
say I need a custom number of wheels.
## iterate over arrays
```javascript
 
var oldArray = [1,2,3,4,5];
var newArray = oldArray.map(function (x){
  return x+3;
});

```
