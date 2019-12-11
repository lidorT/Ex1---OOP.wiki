## complex_function Interface:

###  This interface represents a complex function of type y=g(f1(x), f2(x)), where both f1, f2 are functions (or complex functions), y and x are real numbers and g is an operation: plus, mul, div, max, min, comp (f1(f2(x))). 

**void plus(function f1)-** Add to this complex_function the f1 complex_function. f1 is the complex_function which will be added to this complex_function.

**void mul(function f1)-** Multiply this complex_function with the f1 complex_function.f1is the complex_function which will be multiply be this complex_function.

**void div(function f1)-** Divides this complex_function with the f1 complex_function.f1is the complex_function which will be Divides be this complex_function.

**void max(function f1)-** Computes the maximum over this complex_function and the f1 complex_function.f1 is the complex_function which will be compared with this complex_function - to compute the maximum.

**void min(function f1)-** Computes the minimum over this complex_function and the f1 complex_function.f1 is the complex_function which will be compared with this complex_function - to compute the minimum .

**void comp(function f1)-** This method wrap the f1 complex_function with this function: this.f(f1(x)). f1 is a complex function.

**function left()-** returns the left side of the complex function - this side should always exists (should NOT be null). a is a function representing the left side of this complex funcation.

**function left()-** returns the right side of the complex function - this side might not exists (aka equals null).
a is function representing the left side of this complex funcation.

**Operation getOp()-** The complex_function oparation: plus, mul, div, max, min, comp.

