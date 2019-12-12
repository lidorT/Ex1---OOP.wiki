# Functions_GUI
#### * This class implements functions interface, this class main goal is to create a class that will be able to create a plot of the Compelex Functions , Polynoms and Monoms.
#### * This plot could be initialized from a Code or from a text file.
#### * On this wiki we will explain the functions that helps us to create the plot.

**Function_GUI fields -** this class has two fields, one is an Array List field name GuiList which will contain an array List of functions (the data itself) the other field is a "colors" array which will contain the colors of the plots.

**boolean add(function e)-** this functions simply checks if a given function is already exist in the array list if it so return false else add her to the array list and return true.

**boolean addAll(Collection<? extends function> c)-**  simply adds all the collection functions into the array list using the add all java utill command.

**public void clear()-** Simply do the .clear command which will erase all the data inside the array list.

**boolean contains(Object o)-** simply return the arrayList.contains(O) (java utill command ) in order to check if the array list contains the Object O or not , return true if O is in the list else false.

**boolean containsAll(Collection<?> c)-** same as the above function (contains) the only different is that here we checks about a full collection of functions.

**boolean isEmpty()-** check if the array list is empty with the isEmpty of java utill command ture if it empty else false.

**Iterator<function> iterator()-** creates an iterator for the Array List.

**boolean remove(Object o)-** remove an object from the arrayList.

**boolean removeAll(Collection<?> c)-** removes all objects inside the collection from the array List.

**boolean retainAll(Collection<?> c)-** retains only the elements in this list that are contained in the specified collection. In other words, removes from this list all of its elements that are not contained in the specified collection.

**int size() -** returns this arrray list size.

**Object[] toArray()-** Returns an array containing all of the elements in this list in proper sequence (from first to last element).  The returned array will be "safe" in that no references to it are maintained by this list. (In other words, this method must allocatea new array). The caller is thus free to modify the returned array.

**<T> T[] toArray(T[] a)-** Returns an array containing all of the elements in this list in proper sequence (from first to last element); the run time type of the returned array is that of the specified array. If the list fits in the specified array, it is returned therein. Otherwise, a new array is allocated with the run time type of the specified array and the size of this list. If the list fits in the specified array with room to spare(i.e., the array has more elements than the list), the element in the array immediately following the end of the collection is set to null. (This is useful in determining the length of the list only if the caller knows that the list does not contain any null elements.)

**void initFromFile(String str) throws IOException -** this functions creates a text file and saves the functions within "this" array list into the text file. first we create an iterator to run all over the array then we create a StringBuilder  that checks each object in the array list convert it to string and writes it inside the file if it can't find the file itself we returns it trace in order to locate him.

**void saveToFile(String temp) throws IOException-** this functions is saving the string values into a file, in order to do so we created a StringBuilder named strBuilder after that we created a function iterator and running on all the functions each time we find a function we area appending the functions.toString after that we are using append to "\n" to get a line between each functions we used try and catch and there we created a new PrintWriter and there we try to write using the string builder we made if we succeed then all good if catch appear we print stack trace.

**void drawFunctions(int width, int height, Range xRange, Range yRange, int resolution)-** this functions draw the functions on the plot. we get as input the width height the x and y lines ranges and the resolution. first set the canvas size with the "setCanvasSize" command of java and place as inputs there the width and height we got. after that we set x and y scales with the use of the command setCanvasSize and our inputs are the xRangeand yRange ranges , we insert xRange/yRange.get_Min and xRange/yRange.get Max functions, after that we set the Grid with xRange and yRange. after that we set the pen Radius to 0.004 we set a double parameter named step to be xRange.get_max()-xRange.get_min())/resolution this step goal is to create dots each time in order to get a graph the iterator will run after that and pull the color from the array of the colors and set the pen color command after that comes a loop in order to draw each line, save the jpg and we are done.

**void setGrid(Range xRange, Range yRange)-** this function goal is to set the grids of the plot. we gets as an input the x range and the y ranges. first we create a loop to run on the y axis therefor we start the loop at yRange.Max  till we get to yRange.Max.Min each run i will be -- we set the pen color and radius after that we do the same for the x axis.

**void drawFunctions(String json_file)-** this function goal is to is to read from the json file the require parameters in order to send drawFunctions , we set parameters for column comma '[' and ']' we search inside the file for strings such as "width" "height" "Resolution" and ranges of x and y after having this set the right parameters to the values from the file and sends it back to drawFunctions function.
 
