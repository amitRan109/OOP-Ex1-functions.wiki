
### Public Polynom (Srting s) 
 gets string of polynom and make a linkedList in type of monom.
### Private void addToList(Monom m) 
 gets monom and add it to the linkedList.
### Public String toString(Monom m) 
return string from the corrent polynom
### Public double f(double x) 
return the value of the monon with specific x.
### Public void add(Polynom_able p1) 
add the corrent polynom to another one.
### Public void add(Monom m1) 
add monom to the corrent polynom.
### Public void substract(Polynom_able p1) 
subtract polynom from the corrent polynom.
### Public void multiply(Polynom_able p1) :
multiply two polynoms.
### Public Boolean equals(Polynom_able p1) :
return true if the two polynoms are equals. 
### Public Boolean isZero() 
return true if this polynom is 0.
### Public double root(double x0, double x1, double eps) 
return the value of x when f(x)=0 (f is the corrent polynom).
### Public Polynom_able copy() 
deep copy of the corrent polynom.
### Public Polynom_able derivative() 
return the polynom's derivate.
### Public double area(double x0, double x1, double eps) 
return the area between two functions (forms os polynom) only if it over the x axis.
### Public Iterator<Monom> iterator() 
return pointer to the head of the linkedList.
### Public void multiply(Monom m1) 
multiply polynom and monom.
### public function initFromString(String s)
make new polynom from string.