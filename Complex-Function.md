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
![ComplexFunction Example](https://imge.to/i/vwisjZ)
