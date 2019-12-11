#Complex Function
#### * This class represents a ComplexFunction which is a combination of number of Polynoms at the form of : " Operator(Polynom,Polynom) ".

#### * ComplexFunction is able to hold n Polynoms and n/2 Operators at the form of:
#### Operator(Operator(Polynom,Polynom),Operator(Polynom,Polynom)) for example.
#### * This class supports number of mathematical methods such as multiply,divide,plus and more.
#### * The data structure we used to hold the information is at the form of an array list that holds nodes, each nodes has one or two Polynoms , the operator between the two Polynoms and the operator between each node.
#### * Each ComplexFunction has fields named left and right to represent the formula inside the parenthesis.
#### * Each ComplexFunction has a field named op that holds the operator between two ComplexFunction.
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


