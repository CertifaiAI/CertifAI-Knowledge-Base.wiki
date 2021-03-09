## Understanding ArrayList

In this section, we will learn on how to work with `ArrayList`. But, before we jump into `ArrayList`, let us understand what is an `array`.

<br/>

### What is an array?
An array is a container object that holds a collection of data of the same type. The **size of an array cannot be changed** once we created it. 

<br/>

### Create Arrays in Java
Let say we want to create an array of strings. First, we have to declare an array by defining the variable type which is `String` with square bracket, `String[]`.
Then to assign values, simply place all the values inside the curly braces, `{value1, value2, ..}` as follows:
```
// declare and initialize an array
String[] fruits = {"Orange", "Apple", "Banana"};
```
Now, we have an array named `fruits` that can hold `String` values and the values are `Orange`, `Apple` and `Banana` which are listed inside the curly braces.

<br/>

### Size of an array
The size of the array is `3` since the array holds three values. We can simply know the size of the array by counting the elements of the array. However, if the size of the array happens to be very big, we can run the following code:
```
// size of an array
System.out.println(fruits.length);

// output:
3
```

<br/>

### Accessing the elements of the array
Now we know that our array has `3` elements, we can access to each element. To access the elements, we first need to know about the `index`.
In short, `index` is the location of the elements. The first element will be at index `0`, the second element will be at index `1` and so on. 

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
Note that we can only access element with index number within the range of `0` to `n-1`, where `n` is the **size of the array**. For this case, we can use any integer from `0` to `2` for the index number. Let say we still want to try to access the element at index `3` from the `fruits` array, we will encounter `ArrayIndexOutOfBoundsException` since there is no element at index `3` as image below: 


![image](https://user-images.githubusercontent.com/77421349/110428893-08e4a380-80e5-11eb-99b3-ec59c0f369f5.png)

`ArrayIndexOutOfBoundsException`:

![ezgif com-gif-maker](https://user-images.githubusercontent.com/77421349/110432838-a5f60b00-80ea-11eb-99bd-8e5d9925f90a.gif)


Do remember that the size cannot be modified. We cannot remove an element neither add a new one. We cannot change the number of values (for this case, we have 3 elements), but we can change the values as follows:
 
```
// change the first element of an array
fruits[0] = "Kiwi";
System.out.println(fruits[0]);

// output:
Kiwi
```

Now we have understand the basic of array, we can dive into `ArrayList`.

<br/>

-----------------------------

### What is ArrayList
`ArrayList` is an array but unlike `array` that we discussed previously, the size of an `ArrayList` can be changed, which mean, **we can add and remove elements** from `ArrayList`.

<br/>

### Create ArrayList in Java
Let say we want to create an `ArrayList` object named `fruits` that stores strings, the syntax is as follows:
```
// create an ArrayList object that holds string
List<String> fruits = new ArrayList<>();
```

`ArrayList` has many method, and we will only explain on the `add()` method. The `add()` method is used to add elements into the `ArrayList` as follows:
```
// add element to an ArrayList
fruits.add("Orange");
fruits.add("Apple");
fruits.add("Banana");

// print elements
System.out.println(fruits)

// output:
[Orange, Apple, Banana]
```

<br/>

### Usage of ArrayList in Deeplearning4j project
We use ArrayList when dealing with `LocalTransformExecutor`. We can look an example in `WomenChessPlayer` which located as follows:
```
TrainingLabs > dl4j-labs > src > main > java > ai.certifai > solution > datavec > loadcsv > WomenChessPlayer
```
![rr](https://user-images.githubusercontent.com/77421349/110442443-d000fa80-80f5-11eb-96ff-5e09ca350c5b.png)

In `WomenChessPlayer`, we created an ArrayList named `originalData` that holds an ArrayList of Writable objects. The reason we want `originalData` to hold the ArrayList of Writable object is because we want to add `recordReader.next()` which returns an ArrayList of Writable objects into `originalData`.

Failed to add the records from `recordReader` into `originalData` will result in error since we declared the ArrayList which is `originalData` but has not been initialized.

Let say we comment out a few line of the previous code as follows:

![image](https://user-images.githubusercontent.com/77421349/110448601-4b65aa80-80fc-11eb-9175-698ad72042c1.png)

Once we run the program, we will get an error like this:

![ezgif com-gif-maker (2)](https://user-images.githubusercontent.com/77421349/110449328-0db55180-80fd-11eb-91f0-817d1adc2e8a.gif)