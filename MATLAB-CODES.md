- We create a coding file by "New script"

- We code in MATLAB with Python language 

- We write code on file script

- We run the written code on Command Windows 


- [command windows] clear : to clear the created parameters that running to run other parameter instead 

- [command windows] clc : to close all the code that run on Command Windows



- [plot] x_axis = start:stop /ex/ n=-4:4 

- [plot] y_axis = [integers ] /required/ when you plot x-axis must relate collectly in y-axis

- /ex/ impulse = [zeros(start1,stop1) 1 zeros(start2,stop2)]  

- [plot] stem(X,Y,'filled',LineSpec,options)

- [plot] axis(limits) 

<img width="683" alt="axis" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/0bfaedcc-e51e-40ff-9e56-608d6047c305">

- axis([min_x max_x min_y max_y]) 

- when you use stem and axis together

- [plot] subplot(m,n,p) 

- you can create sub-graphs on one time display , maybe just for comparing 

- note that we use it constructly in term of matrix , so we use rows number(m) , cols number(n) , position(p) as parameter of subplot(m,n,p)

- [operation]

**Basic Arithmetic Operations:**

- [operation] Addition: +

- [operation] Subtraction: -

- [operation] Multiplication: *

- [operation] Division: /

- [operation] Exponentiation: ^ or **

- [operation] Element-wise operations: You can add a dot (.) before the operator to perform element-wise operations on arrays. For example, A .* B performs element-wise multiplication between arrays A and B.

**Matrix Operations:**

- [operation] Matrix multiplication: *

- [operation] Element-wise matrix operations: Same as element-wise operations for arrays.

- [operation] Transpose: Use the ' operator or the transpose() function.

- [operation] Inverse: Use the inv() function.

- [operation] Determinant: Use the det() function.

**Math functions and parameters**

- [math parameter] pi , not Pi or PI

- [math function] usally sin(2*pi*sampling_number*n) /note/ sampling_number determined sampling frequency.

- [math function] exponential function  , e = integer.^n by n is sequence of integer 

- [math function] expo(number) , we can write in this form too

- [math function] complex number = a + bj which a = real number and b = imagin number 

- [math function] there four things that we can show about complex number , if x=expo(number)

- 1.) real(x)

- 2.) imag(x)

- 3.) abs(x)

- 4.) angle(x)

**random**

1.rand  , to random only positive numbers

rand(3) means 3 x 3 (3 rows 3 cols) of positive numbers

rand(2 , 3) means 2 x 3 (2 rows 3 cols) of positive numbers


2.randn , to random real numbers (positive and negative)

randn(1 , 5) 

3.randn(size(n)) when n = sampling integer limits (ex n = -20:20)

to random by the size of n

**MATLAB dataset**

- a built-in dataset in MATLAB's Statistics and Machine Learning Toolbox. 

- see more on "help datastore"



