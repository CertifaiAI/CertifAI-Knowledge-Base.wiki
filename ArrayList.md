## Understanding ArrayList

In this section, we will learn on how to work with `ArrayList`. But, before we jump into `ArrayList`, let us understand what is an `array`.


### What is an array?
An array is a container object that holds a collection of data of the same type. The **size of an array cannot be changed** once we created it. 


### Initializing Arrays in Java
Let say we want to create an array of strings. First, we have to declare an array by defining the variable type which is `String` with square bracket, `String[]`.
Then to assign values, simply place all the values inside the curly braces, `{.., values, ...}` as follows:
```
// declare and initialize an array
String[] fruits = {"Orange", "Apple", "Banana"};
```
Now, we have an array named `fruits` that can hold `String` values and the values are `Orange`, `Apple` and `Banana` which are listed inside the curly braces.


### Size of an array
The size of the array is `3` since the array holds three values. We can simply know the size of the array by counting the elements of the array. However, if the size of the array happens to be very big, we can run the following code:
```
// size of an array
System.out.println(fruits.length);

// output:
3
```

### Accessing the elements of the array
Now we know that our array has `3` elements, we can access to each element. To access the elements, we first need to know about the `index`. In short, `index` is the location of the elements. The first element will be at index `0`, the second element will be at index `1` and so on. 

![image](https://user-images.githubusercontent.com/77421349/110417005-b5b42600-80cf-11eb-9a07-327ba746dc82.png)

From the table above, we now know that `Orange` is at index `0`, `Apple` is at index `1` and `Banana` is at index `2`. We can then access the element using the index number as follows:

```
// access the first element - Orange
System.out.println(fruits[0]);

// access the second element - Apple
System.out.println(fruits[1]);

// access the third element - Banana
System.out.println(fruits[2]);

// output:
Orange
Apple
Banana
```

Do remember that the size cannot be modified. We cannot remove an element neither add a new one. We cannot change the number of values (for this case, we have 3 elements), but we can change the values as follows:
 
```
// change the first element of an array
fruits[0] = "Kiwi";
System.out.println(fruits[0]);

// output:
Kiwi
```

Now we have understand the basic of array, we can dive into `ArrayList`
