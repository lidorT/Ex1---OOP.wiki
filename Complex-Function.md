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

**ComplexFunction(function f1,Operation op, function f2)-** this functions gets two functions and an operation. after getting the inputs we check the instance of the functions , if both of them are Polynoms so we create a "temp" Node that holds both of them and we set his P_op to be the input operations.
if we get 1 function which is at the instance of ComplexFunction and the other functions is a Polynom we create a "temp" Node that will hold the polynom and set his left to be the input f1, his P_op to be None and his right to be null and his G_op to be the given "op" input. After that we are using a copy function that makes a deep copy of an ArrayList , each node we copy we insert into "this" and the final result is that we have a ComplexFunction that holds all the input data.
If we get two ComplexFunctions as f1 and f2 we create two ArrayLists and inserting each Node of the lists to "this" after inserting each Node of List1(which is the ArrayList of f1) we set the last Node G_op to be the input "op" and starts to insert all the f2 Nodes into " this " aswell, inserting all the Nodes is done by a Node iterator.



