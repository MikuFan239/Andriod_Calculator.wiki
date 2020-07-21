# **Aspects of System**
### Layout
You can find code for the layout of this application via the link below:
https://github.com/MikuFan239/Andriod_Calculator/tree/master/Simple_Calculator/app/src/main/res/layout

### Java Code
You can find all java code via the link below:
https://github.com/MikuFan239/Andriod_Calculator/blob/master/Simple_Calculator/app/src/main/java/com/example/simple_calculator/MainActivity.java

It contains to files:
1. MainActivity.java: it is the file that implements the main activit of the calculator app interface, that develop the method for each button's function 
                      which associates with activity_main.xml.

1. Evaluate.java: it is the helper class that help us to evaluate arithmetic expression with parentheses.

### Other Files
1. Icon file: https://github.com/MikuFan239/Andriod_Calculator/blob/master/Simple_Calculator/app/src/main/icn_calculator-playstore.png

1. Basic setting for application such as icon file name, app name and etc. https://github.com/MikuFan239/Andriod_Calculator/blob/master/Simple_Calculator/app/src/main/AndroidManifest.xml

1. Icon setting: https://github.com/MikuFan239/Andriod_Calculator/tree/master/Simple_Calculator/app/src/main/res

1. Application name: https://github.com/MikuFan239/Andriod_Calculator/blob/master/Simple_Calculator/app/src/main/res/values/strings.xml

# **Package Diagram**

![](https://github.com/MikuFan239/Andriod_Calculator/blob/newFunctions/Package%20Diagram.png)

# **Future Development**

### Suggest Additional Feastures
1. Adding Linear layout which allows button and text view atuo resize in different size of screen.
1. Allowing fucntions such as sin, cos, pow, and etc. 
1. Parentheses that allow percentage function.

### Tips for Improvement on Current System:
1. The parentheses arithmetic expression does not allows percentage function, so **revise the private method bracketCal to enable percentage in parentheses operations.**
1. Revise the bracketCal method that allows evaluate arithmetic expression without the help of Evaluate class.
1. The delete operation does not allows percentage function.