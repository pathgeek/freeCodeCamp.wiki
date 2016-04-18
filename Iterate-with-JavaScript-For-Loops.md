You can run the same code multiple times by using a loop.
The most common type of JavaScript loop is called a "for loop" because it runs "for" a specific number of times.
For loops are declared with three optional expressions separated by semicolons:

              for ([initialization]; [condition]; [final-expression])

initialization statement:  
1. is executed one time only before the loop starts. 
2. is typically used to define and setup your loop variable.

condition statement:
1. is evaluated at the beginning of every loop iteration 
2. will continue as long as it evalutes to true. 
3. When condition is false at the start of the iteration, the loop will stop executing. 
      if condition starts as false, your loop will never execute.

Final-expression: 
1. is executed at the end of each loop iteration, prior to the next condition check 
2. is usually used to increment or decrement your loop counter.

In the following example we initialize with i = 0 and iterate while our condition i < 5 is true. We'll increment i by 1 in each loop iteration with i++ as our final-expression.

    var ourArray = [];
    for (var i = 0; i < 5; i++) {
      ourArray.push(i);
    }

ourArray will now contain [0,1,2,3,4].
Instructions

Assignment: 
Use a for loop to work to push the values 1 through 5 onto myArray.