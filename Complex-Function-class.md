### public ComplexFunction(Operation op, function p1, function p2)
 make a new complexfunction fron 2 functions and operation. 
### public ComplexFunction(String op, function p1, function p2)
 make a new complexfunction fron 2 functions and operation. 
### public ComplexFunction(function f1)
 make a new complexfunction one function. 
** the complex function realized by Nodes that have 4 params: function, left, right, operation.
### public double f(double x)
 return fRecurs. 
### private double fRecurs (Node n, double x)
 return the value of this complexfunction at the point x. 
### public function initFromString(String s)
 make a new complexfunction from a string. 
### public function copy()- 
Create a deep copy of this function.
### public void plus(function f1)
 plus this function to the corrent function. 
### public void mul(function f1)
 multiply this function to the corrent function. 
### public void div(function f1)
 divide this function to the corrent function. 
### public void max(function f1)
 return the max function. 
### public void min(function f1) 
 return the min function. 
### public void comp(function f1)
 made composition between 2 functions. 
### public function left()
 return the left function. public function right()- return the right function. 
### public String toString()
 return the string of this function. 
### public boolean equals(Object obj)
 check if the object is equals to the current function. (we make an issue about it).
### private Operation makeOpFromString (String s)
 make operation from string