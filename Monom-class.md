### public Monom(double a, int b)
gets 2 params and make the first to be the monom's coefficient and the second to be the monom's power.  
### public Monom(Monom ot)
make new monom that same as the corrent monom.
### public double get_coefficient()
return the value of the monom's coefficient.
### public int get_power()
return the value of the monom's power.
### public Monom derivative()
return the derivate of the monom. 
### public double f(double x)
return the value of the monon with specific x.
### public boolean isZero()
return true if the corrent monom is zero.
### public Monom(String s)
make new monom from string.
### public void add(Monom m)
add two monoms with the same power.
### public void sub(Monom m)
Subtract between two monoms with the same power.
### public void multipy(Monom d)
multiply monom d with the corrent monom.
### public String toString()- 
return monom form of ax^b.
### public void set_coefficient(double a)-
gets number and change the coefficient to be this number.
### public void set_power(int p)
gets number and change the power to be this number.
### private static Monom getNewZeroMonom()
return the zero Monom (0x^0).
### public function initFromString(String s)
make mew Monom from string.
###public boolean equals (Monom m1)
return true if the two monoms are equals