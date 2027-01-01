###
 (https://github.com/SuperSimpleDev/html-css-course/blob/main/1-exercise-solutions/lesson-01/README.md)

* opacity value => btwn 0 & 1
* block tags -> p, div etc
* inline tags -> span, strong, i, em etc

* inline tags have some problem with margin like it takes margin defaultly makfin the div tags together without space soles this probelm but not easy to read code. => solution is: GRID



* for grid layout is more rigid : changing positions will be affecting the code

targetting a placeholder in an input elemnt using a psudo class using ::
eg: ```
classname::placeholder{property: value}
```


positon 

static, fixed
top -> specifies how far the element should be from top

* if u need to resizze the fixed position we need to use top, bottom, left, right are other properties. giving any of these together will strech (eg: left: 50px; right: 50px)

if dont need to resize then set height and width

* poition -absolute also have the same properties of fixed. but they behave differently!


difference: 
fixed = placced in the browser window.
(doesnt move when we scroll.)

absolute = placed on the page.
(moves when scrolled.)

* white-space  property empties white space.
* pointer-events: none ; removes the div elements or other elements properties reflect or overlap.