## public Monom(double a, int b)- 
בנאי שמקבל שני פרמטרים ומעדכן את המקדם ואת החזקה של המונום להיות ערכי הפרמטרים.
## public Monom(Monom ot)- 
בנאי מעתיק שמקבל מונום ומעדכן מונום חדש בערכי המונום שהתקבלו.
## public double get_coefficient()-
 מתודה שמחזירה את ערך המקדם.
## public int get_power()-
מתודה שמחזירה את ערך החזקה
## public Monom derivative()- 
פונקציה שמחזירה את נגזרת המונום.
## public double f(double x)- 
פונקציה שמקבלת ערך איקס ומחזירה את ערך המונום לפיו.
## public boolean isZero()- 
פונקציה שמחזירה אמת אם ערכי המונום הם 0.
## public Monom(String s)-  
פונקציה שמקבלת מחרוזת והופכת את המחרוזת למונום.
## public void add(Monom m)- 
פונקציה שמקבלת מונום ומעדכנת את המונום הנוכחי להיות חיבור של שני המונומים . במידה ואין להם את אותה החזקה המונום שלנו לא משתנה.
## public void sub(Monom m)-
 פונקציה שמקבלת מונום ומעדכנת את המונום הנוכחי להיות חיסור של שני המונומים . במידה ואין להם את אותה החזקה המונום שלנו לא משתנה.
## public void multipy(Monom d)-  
פונקציה שמקבלת מונום ומכפילה אותו במונום הנוכחי.
## public String toString()- 
 פונקציה שמחזירה מונום בצורת: 
## public void set_coefficient(double a)- 
מתודה שמקבלת מספר ומעדכנת את המקדם של המונום בערך זה.
## public void set_power(int p)- 
מתודה שמקבלת מספר ומעדכנת את החזקה של המונום בערך זה.
## private static Monom getNewZeroMonom()-
פונקציה שמחזירה את מונום האפס.
## public function initFromString(String s)
פונקציה שמקבלת מחרוזת ובונה ממנו מונום.