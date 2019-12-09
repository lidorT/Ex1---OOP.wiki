# Monom
#### * This class represents a simple "Monom" of shape a*x^b, where a is a real  number and b is an integer (summed a none negative).
#### * The class implements function and support simple operations as: construction, value at x, derivative, add and multiply.
#### * © authors: Zohar and Lidor.

The class has three kind of constructors:

**1. Monom constructor -** this constructor gets as input two variables, ‘a‘ as Double and ‘b’ as an Integer, this constructor create a Monom according to the given inputs such as ax^b.

**2. Monom constructor -** this constructor gets as input an exist Monom and create a new Monom that is equal to the given one.

**3. Monom constructor -** this constructor gets a String as an input and creates a Monom according to the given input for ex: “2.0x^5”. This constructor contains two Boolean parameters: flag and pow which defined as false as default. There are also two Integers parameters named counter_x and counter_pow, at first we run on the entire string and using these two parameters in order to count how many times the characters ‘x’ and ‘^’ exists in the given string. If counter_x or counter_pow is greater than 2 then the given string is incorrect and we throw a RunTimeException (**if the given string contains X we consider it as x). If both counters are smaller than two then we set the Boolean parameters mentioned above as true and we have three kind of cases that we deal with:
Case a – if the string contains both ‘x’ and ‘^’ characters – we define the integers ‘i’ as the index of ‘x’ and ‘j’ as the index ‘^’, after that we substring the string from 0 to ‘i’ in order to get the coefficient and substring from j+1 in order to get the power of the Monom. Notice: if i == 0 it points that our coefficient is 1. If the first character is ‘-‘ we set the coefficient as -1.
Case b- if the string contains only ‘x’ and not ‘^’ – in this case we consider the power as 1 since the given string is at the form of ‘ax’, here ‘i’ represents the index of ‘x’ after that we substring the string from 0 to ‘i’ in order to get the coefficient.
Case c – if the string is only a real number – this case deal with a given string that isn’t include neither the character ‘x’ and the character ‘^’ therefore we assume that this Monom coefficient is the entire string and the power is 0. In this case we have another Boolean parameter named “intOrdouble” which is set to true by default. We check if the first character is equal to ‘+’ and if it so we skip this character and create a new string named n1 without the ‘+’ using the substring function. After that we use try and catch while we try to convert n1 into integer, if it succeed then we know that the given string is legal but the coefficient should be at the type of double therefore we convert it into double. If n1 is not an integer then we catch and change “intOrdouble” into false. If n1 is a double then we do the same process but we try to convert n1 into double if it so then our string is a legal coefficient.
Notice: ** we uses here 2 private methods called “isDouble” and “isInt” that checks if a given string is a double or Integer which will be detailed later on this file.
After dealing with the cases we set the Monom’s coefficient and power according to the written above.

**add –** this function receives a Monom and calculate the sum of the current Monom and the given one. At first we check if the powers of both Monoms is equal if so we set our current Monom’s coefficient to be the sum of both Monom’s coefficients else we throw new RunTimeException.

**substract –** this function substracts two Monoms at first we check of both Monom’s power is equal if it so we set our current Mono’s coefficient as the subtraction result else we throw RunTimeException.

**Multiply –** this function multiply the current Monom with the given one. First we check if one of the Monoms is zero using the “isZero” that checks if the Monom’s coefficient is zero and return true if it so else return false. If the one of the Monoms is zero then we set the current Monom as a zero Monom. If none of the Monoms is zero we checks the current Monom power is equals to zero if so we set our current coefficient as the multiply of both Monoms coefficients and the power as the given Monoms power. If the given Monom power is zero we set our current coefficient to be the multiply of both Monom’s coefficients and the power as the given Monom power. If both Monom’s power is not zero then we set the current Monom’s coefficient as the multiply of both Monom’s coefficients and the current Monom’s power as the summary of both Monom’s powers.

**toString -** this function prints the current Monom as a string using the Monom’s fields.
equals – this function checks if two Monoms are equals. We create two strings and convert the Monoms into strings using the toString<object> function if the two strings are the same it returns true , else false.
#### Private Methods :
**isDouble –** a private booolean method that recives a string and return true if it’s a double else returns false.

**isInt –** a private booolean method that recives a string and return true if it’s an Integer else returns false.

**set_coefficient -** private method to set a coefficient of a Monom.

**set_power -** private method to set a power of a Monom.

**getNewZeroMonom –** a function that creates a zero monom (0,0).