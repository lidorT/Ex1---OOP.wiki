## Functions Interface:

### This interface represents a collection of mathematical functions which can be presented on a GUI window and can be saved (and load) to file. 

**void initFromFile(String file) throws IOException-** Init a new collection of functions from a file. file - the file name, throws IOException if the file does not exists of unreadable (wrong format).

**void saveToFile(String file) throws IOException-** file - the file name, throws IOException if the file is not writable.

**void drawFunctions(int width, int height, Range rx, Range ry, int resolution)-** Draws all the functions in the collection in a GUI window using the given parameters for the GUI windo and the range & resolution.
 @param width - the width of the window - in pixels
 * height - the height of the window - in pixels
 * rx - the range of the horizontal axis
 * ry - the range of the vertical axis
 * resolution - the number of samples with in rx: the X_step = rx/resulution

**void drawFunctions(String json_file)-** Draws all the functions in the collection in a GUI window using the given JSON file. json_file - the file with all the parameters for the GUI window. **Note: is the file id not readable or in wrong format should use default values.**