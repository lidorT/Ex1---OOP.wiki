#Complex Function
#### * This class represents a ComplexFunction which is a combination of number of Polynoms at the form of : " Operator(Polynom,Polynom) ".

#### * ComplexFunction is able to hold n Polynoms and n/2 Operators at the form of:
#### Operator(Operator(Polynom,Polynom),Operator(Polynom,Polynom)) for example.
#### * This class supports number of mathematical methods such as multiply,divide,plus and more.
#### * The data structure we used to hold the information is at the form of an array list that holds nodes, each nodes has one or two Polynoms , the operator between the two Polynoms and the operator between each node.
#### * Each ComplexFunction has fields named left and right to represent the formula inside the parenthesis.
#### * Each ComplexFunction has a field named op that holds the operator between two ComplexFunction.
#### * Each ComplexFuncton has a field named divQ in order to hold the index of spesific divide operators and calculate them correctly late on(will be explaind at "initFromString".
#### * This class has an internal class of Nodes that will be chained in an ArrayList to represent each ComplexFunction.
#### * Each Node has a field named left and right to hold maximum of two Polynoms.
#### * Each Node has a field named P_op in order to hold the operation between the two Polynoms.
#### * Each Node has a field named G_op in order to hold the operation between two Nodes and chain all into 1
#### ComplexFunction.
#### * Example of a ComplexFunction : 
![ComplexFunction Example](https://a.imge.to/2019/12/10/vwisjZ.jpg)

### A Private Node Class:
**Node Constractor -** Node has 2 contractors, 1 is default and the other one receives 2 Plynoms (p1,p2) and 2 operations (P_op and G_op).

**setG_op(Operation op)-** this functions sets the G_op of a spesific node from the Operations ENUM

**copy()-** a function that makes a deep copy of a Node ( creating another Node with the same values).
 
### ComplexFunction:

**ComplexFunction()-** a default constructor, this constructor only creates an ArrayList. 

**ComplexFunction(Polynom p)-** This contractor creates ComplexFunction that holds Polynom p. (p - represent an Object from type Polynom).

**ComplexFunction(function f1,Operation op, function f2)-** this contractor gets two functions and an operation. after getting the inputs we check the instance of the functions , if both of them are Polynoms so we create a "temp" Node that holds both of them and we set his P_op to be the input operations.
if we get 1 function which is at the instance of ComplexFunction and the other functions is a Polynom we create a "temp" Node that will hold the polynom and set his left to be the input f1, his P_op to be None and his right to be null and his G_op to be the given "op" input. After that we are using a copy function that makes a deep copy of an ArrayList , each node we copy we insert into "this" and the final result is that we have a ComplexFunction that holds all the input data.
If we get two ComplexFunctions as f1 and f2 we create two ArrayLists and inserting each Node of the lists to "this" after inserting each Node of List1(which is the ArrayList of f1) we set the last Node G_op to be the input "op" and starts to insert all the f2 Nodes into " this " aswell, inserting all the Nodes is done by a Node iterator.

**public ComplexFunction(String operator, function f1, function f2)-**This contractor works the same as the last explained contractor works they only difference is that we gets the operator here as a string and not as the ENUM Operator, after that we convert it to an ENUM Operator and works the same.

**public ComplexFunction(function f,Operation op)-** we checks if the given function is a Polynom or a ComplexFunction , after that if its a Polynom we build a Node that holds this polynom to his left , set his P_op to None , his right to null and his G_op to None because it will be changed anyway on the future  after that we add him to "this" arrayList, if the given function is a Function we do the same but here we use a counter in order to determine when should the given Operator will be placed ( it should be placed at one before of the last Node ) adding all the Nodes to "this" arrayList and we are all set.

**public ComplexFunction(String s)-** simply gets a String and send it to the "initFromString" method which will be explained later on this wiki.

**public ComplexFunction(function f)-** same as the last contractors , we set both G_op and P_op to None, right to null and the left to the given polynom / inserting the entire arraylist of the given ComplexFunction.

**public void plus(function f1)-** This function goal is to add another polynom / complex function to the current one with the operator '+' therefore we check the instance of the given function , if its a polynom we simply create a Node that his left will be the given polynom , P_op, G_op will be Nones and his right will be null, after that we run on the entire current ComplexFunction arrayList using iterator and stop at the 1 before last node in order to change his G_op to be Plus if the given input function is a ComplexFunction we do the same but we are making a deep copy of each Node that exists on the ComplexFunction. After doin so we will "chain" both functions and the G_op between them will be Plus.

**public void mul(function f1)--* This function goal is to add another polynom / complex function to the current one with the operator '*' therefore we check the instance of the given function , if its a polynom we simply create a Node that his left will be the given polynom , P_op, G_op will be Nones and his right will be null, after that we run on the entire current ComplexFunction arrayList using iterator and stop at the 1 before last node in order to change his G_op to be Times if the given input function is a ComplexFunction we do the same but we are making a deep copy of each Node that exists on the ComplexFunction. After doin so we will "chain" both functions and the G_op between them will be Times.

**public void div(function f1)-** This function goal is to add another polynom / complex function to the current one with the operator '/' therefore we check the instance of the given function , if its a polynom we simply create a Node that his left will be the given polynom , P_op, G_op will be Nones and his right will be null, after that we run on the entire current ComplexFunction arrayList using iterator and stop at the 1 before last node in order to change his G_op to be Divid if the given input function is a ComplexFunction we do the same but we are making a deep copy of each Node that exists on the ComplexFunction. After doin so we will "chain" both functions and the G_op between them will be Divid.

**public void max(function f1)-** This function goal is to add another polynom / complex function to the current one with the operator 'MAX' therefore we check the instance of the given function , if its a polynom we simply create a Node that his left will be the given polynom , P_op, G_op will be Nones and his right will be null, after that we run on the entire current ComplexFunction arrayList using iterator and stop at the 1 before last node in order to change his G_op to be Max  if the given input function is a ComplexFunction we do the same but we are making a deep copy of each Node that exists on the ComplexFunction. After doin so we will "chain" both functions and the G_op between them will be Max. Max idea is to return the maximum function bewteen two given functions in the furute.

**public void min(function f1)-** This function goal is to add another polynom / complex function to the current one with the operator 'MIN' therefore we check the instance of the given function , if its a polynom we simply create a Node that his left will be the given polynom , P_op, G_op will be Nones and his right will be null, after that we run on the entire current ComplexFunction arrayList using iterator and stop at the 1 before last node in order to change his G_op to be Min  if the given input function is a ComplexFunction we do the same but we are making a deep copy of each Node that exists on the ComplexFunction. After doin so we will "chain" both functions and the G_op between them will be Min. Min idea is to return the minumum function bewteen two given functions in the furute.

**public void comp(function f1)-** This function goal is to add another polynom / complex function to the current one with the operator 'Comp' therefore we check the instance of the given function , if its a polynom we simply create a Node that his left will be the given polynom , P_op, G_op will be Nones and his right will be null, after that we run on the entire current ComplexFunction arrayList using iterator and stop at the 1 before last node in order to change his G_op to be Comp  if the given input function is a ComplexFunction we do the same but we are making a deep copy of each Node that exists on the ComplexFunction. After doin so we will "chain" both functions and the G_op between them will be Comp.Comp means we are going to composition two functions.

**public function left()-** this functions returns the left side of the complex function at the form of a function - this side should always exists (should NOT be null). we do this using a pramater called counter which will be equal to the current ComplexFunction arrayList size, after that we create a ComplexFunction named temp which will be returned at the end, then we run on the entire current ComplexFunction arrayList using iterator and makes a deep copy of each Node there , the clone will be placed inside the temp ComplexFunction and each run of the iterator the counter will be decreased by 1 , we have an if that checks if we are stnading on the 1 before last Node , if we do we break the run in order to contain only leftSide of the current function inside temp ComplexFunction, after that we return the temp function.

**public function right()-** this function returns the right side of the complex function at the form of a function. in order todo so we first checks if this ComplexFuntion arrayList is at the size 1 and if it so it means it has no right side so we return nul, we crate a ComplexFunction named temp if the size of the arrayList is not 1 then we sipmply add the Node at the place "size-1" of the array list to the temp ComplexFunction and returning temp.

**public Operation getOp()-** The function return the last Node G_op operation at the form of:  plus, mul, div, max, min, comp, To do so we check if this ComplexFunction arrayList is at the size 1 if it is we simply return the G_op of the Node at the arrayList, it this arrayList size is bigger than 1 we simply return the G_op of the Node at the place "this.functionArrayList.size-2" and thats how we get the opreator between left to right of the given complexFunction.

**public function copy()-** this function returns a deep copy of this complex function. to do so we create a ComplexFunction named temp and with the use of an iterator we run on the current ComplexFunction arrayList and makes a deep copy of each node using the (NodeClass)Copy() function which have been explained earlier after that we insert the copy of the node to temp's arrayList and returns it.

**public function initFromString(String s)-** This functions gets a string as an input at the form of "operator(function,function)" and creates a ComplexFunction from it notice that the string may contain lots of operators in it such as the next example : "plus(div(+1.0x +1.0,mul(mul(+1.0x +3.0,+1.0x -2.0),+1.0x -4.0)),2.0) ".
this functions is complicated and therefore will be explained in details.
The first thing we do is send the given string to a private functions named "clear_spaces" which will be explained later on but in short it removes each space character from the given string to avoid potential errors , after that we use String to lower case java command to change each caracter to a lower one for the same reason.Then , we send the string to a private method named CheckString that will be explained later aswell but her main issue is to check if the string is at the form of the examples abve, if its not it returns false and then we used try and catch because the given string could contain only Polynom in it then we try to create a Polynom from the given string via the Polynom(String) constructor which is explained at the Polynom Class wiki if we succeed then we creates a Node that hold to his left the given polynom and other values to none and null, if can't create a polynom then it means that the input string wasn't at the form is should have been so we throw RuntimeException to fix the input string. Then we create a string named temp that holds the given string and an Operation named tempOp which is set to None at this moment. we starts a loop with the stop condition if the temp.length is !=0 since we will change temp each time we run. 
Each run we will use 4 private methods that will be explained later on but in short here is what each function does:
Close_Index - gets the first index of the character ')'
Open_Index - gets the first index of the character '('
Comma__Index - gets the index of the comma between two given parenthesis 
Check_case - decide which part of the parenthesis should be dealt now (left,right) we need to know if we already dealt with left or right or both of them in order to keep substring correctly.
we create 4 ints named : end,start,comma,case which will be set to the returned values of the above 4 functions respectively. Now we will check the case, if we are dealing with case 1 it means that the part of the string that we work on now is at the form of "Operator(f1,f2)" at this case we cut string and set a new string s1 = f1 string and s2 =f2 string we creates two polynoms from those strings named p1 and p2 after that we creates a tempNode named tempNodeC which holds all of the aboves data (tempNodeC = new Node(p1, tempOp, p2, Operation.None)) and add this node to "this" arrayList.
after that we will cut the string and remove the entire part that we used from the string temp and keep on checking cases.
if we are dealing with case 2 it means the string we are dealing now is at the form of "operator(   ,function)" it can be caused if we had before a string at the next form : " operator(operator(function f1,function f2),function f3) " then we will set tempOp to be the correct opreator using get_op function which returns the operator between '(' and ',' after that we will set the last node till now G_op to be that tempOp operator ,  we will create a new node that will hold the above relevent data and will insert him into "this" arrayList.
if the case is 3 we will do the same as we did on case 2 but with 1 different here the divQ which is a Queue comes into handy we check the opreator that should be inserted and if the operator is Divide we insert the index of the Node that we are going to enter inside the queue in order to calculate its value correctly on f(x) function in the future. (there is a different between div(function f1 , f2 ) to div (function f2 , f1 ) and according to the operators order we need to know which one is the Numerator and which one is the denominator later on .
after that we simply set this complexFunction left and right fileds correctly using the Left() and Right() functions which have been explained earlier and we are good to go.



