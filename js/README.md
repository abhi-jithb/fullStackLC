### Overview
* used for making websites.
* case sensitive
```
 document.body.innerHTML = 'hello'
 
> this will be displayedon the body of the website. ie.on the monitor. and not on the console.

 ```

 ### single quotes  || double quotes => both represent same thing: an empty string!

 > Choosing one over other depends on the developers coding style!!

>  difernce bten document.body.innerHTML = '' || document.body.innerHTML = "" || document.body.innerHTML = null

```
All represent the same => make the body empty
```
```
"" || '' => assigns Empty String.
null  (coerced to "")  [means that JavaScript automatically converts the null value into an empty string ("") behind the scenes so it matches the data type innerHTML expects.]

```

* In JavaScript, "coercion" is the automatic conversion of a value from one data type to another (like turning a number or null into text).