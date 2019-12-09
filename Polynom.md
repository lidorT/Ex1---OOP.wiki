# Polynom
#### * This class represents a Polynom at the form of: " 5x^5+3x^4+2x+6 " for example.
#### * The class implements function and support operations as: multiply , plus , minus , derivative and more.
#### * The class is also able to calculate [Riemann's Integral](https://en.wikipedia.org/wiki/Riemann_integral) of a Polynon.
#### * The class is also able to calculate the root of a given Polynom.
#### * © authors: Lidor and Zohar.

**Polynom() -** Default constructor that build zero Polynom.

**Polynom(string s) –** Init a Polynom from a String such as: {"x", "3+1.4x^3-34x","3x^3+2x-5"} , this constructor runs on the string and save each Monom in a string array named “arr”, we know to divide them when we find the characters "-" or "+". using while loop that runs until he finds the characters ‘+’ or ‘-‘ (note: if the first character of the string is ‘-‘ or ‘+’ then we skip this character). After filling the inside string array with the Monoms we send each one of them to the Monom’s string constructor and then storage them inside the Polynom ArrayList of Monoms named Monom_List after that our Polynom contains each one of the given Monoms in the string.

**F(double x) –** this function calculate the value of f(x) by giving x, we define Monoms iterator and calculate Monom’s f(x) for each Monom of the Polynom and summary all of them to the variable ‘ans’ and return ‘ans’. add(Polynom_able) - This function calculating the sum of two Polynoms and combine them into the current Polynom , we created an inside iterator which will run on the input Polynom and create a new Monom for each Monom the given Polynom has instantly after creating the new Monom we summary him inside the current Polynom array list (Monom_List) using the Monom’s add function.

**add (Monom) –** This function add a given Monom into the current Polynom using an iterator that checks if the given Monom power is already exist inside the Polynom if it we compare them coefficients and if them sum is equal to zero we remove this Monom from the Polynom, if else we add the new Monom into the Polynom using the Monom’s add functions. We use and iterator to run on the entire Polynom Monoms.

**substract(Polynom_able) -** This function gets polynom_able from the user that will be subtract it of the current Polynom using iterator to run on the entire polynom_able and the Monom’s substract function.

**Substract(monom) -** This function subtract the given Monom from the current Polynom. This function based on the add function , we multiply to given Monom coefficient with -1 and send it to add.

**Multiply (polynom_able) -** This function receives a Polynom_able and multiply it with the current Polynom we first check if one of the given Polynoms is equal to zero, if it so we define the current Polynom as zero. we create 2 iterators in order to run on the Monom_list of the Polynoms and we multiply each Monom with the current Polynom using the Monom’s multiply function.

**Equals (Polynom_able) -** This function compares a given Polynom_able to the current Polynom and returns true if they are equals else return false. We create three iterators, two for the given Polynom_able and one for the current Polynom. We also create an Integer variable named size in order to save the first Polynom_able size using the first Polynom_able iterator, if the size of the given Polynom_able and the current Polynom are not the same we return false else we keep checking each Monom of them using the other two iterators and the Monom’s equal function.

**isZero -** This function checks if the current Polynom is a Zero Polynom using an iterator and check if its 0.
Root – Prints the root of f (x) with error of EPSILON , first of all we check if f(x0) * f(x1) >= 0 if so we throw a RunTimeException since the function is not passing throw x axis. We create a double variable named ‘c’ that equal to x0 after that we open a while loop and inside of it we calculate each time the middle point and mark c as the middle point, each run inside the loop we check if f(c)*f(x)<0 if it so x1=c if not x0=3. Then we check if the middle point is equal to zero , if so we break the loop and return c as the root , if its not the while loop will stop when (x1-x0 ) is smaller than EPSILON.

**Copy -** This function performs a deep copy of a given Polynom and transform it to a Polynom_able. we create Polynom_able p1 in order to copy the current Polynom to p1. iterpoly is an iterator that run on the current Polynom. we build a new Monom m that holds the current Polynom’s Monom and add it to p1 after that we return p1.
Derivative - This function derivative the current Polynom and returns it as a Polynom_able. We build 1 iterator for the current Polynom in order to run on the Polynom Monoms. m is a Monom of Polynom,
we send him to Monom’s derivative method and save him in the Polynom_able p1. in the end we return p1.
Area – this function calculate the area of ta given Polynom using the Riemann’s integral from x0 to x1 in epsilon steps. At first we check if f(x0) and f(x1) are lower than 0 and if they not we throw a RunTimeException error, we use a double variable named ‘sum’ and we are using a loop while i<=x1 and his steps are i+=eps, each time we calculate the summary of f(i)*epsilon and save the result, at the end we return the summary as the answer.

**Iterator -** an Iterator of Monoms to run over the current Polynom

**multiply(Monom m1) -** This function gets a Monom and multiply it with the current Polynom using and iterator to run on the current Polynom and the Monom’s multiply function.

**toString -** This function prints as a string the current Polynom, at first we sort the Polynom’s Monom_list in order to later print it in a decreasing order, after that we are using an iterator that will run on the entire current Polynom, a temp Monom in order to save each Monom of the Polynom and send it to the Monom’s to string function and a temp string named maybe to deal the character ‘-‘ , it we find a ‘-‘ we simply print the Monom but if we find the character ‘+’ we add the character ‘+’ to the string before printing the Monom in order to conclude this character as well. At the end we deal with a situation which the first Monom is a positive one and we don’t want to start the Polynom with + so we just substring the answer from 1.