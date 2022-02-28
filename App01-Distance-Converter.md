# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Output an error message for an invalid distance entered
4. Convert that distance into feet
5. Output the equivalent distance in feet
6. Input a distance in feet and convert it to miles     
7. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

8. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
9. Prompt the user to select which unit to convert to (Miles, feet or Metres)
10. Convert the from distance entered into the to distance using the selected units.
11. Output the distance in the to distance units.     

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

12. A Mobile Phone App version of the distance converter or
13. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
### Class Diagram
*The student should add a Class diagram of their completed App01 here*

## Required Screenshots
### Screenshot 1 
One Sample Conversion with valid data

![Screenshot](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App01/screenshot1.PNG)
### Screenshot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.

![Screenshot](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App01/screenshot2.png)
### Screenshot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.

![Screenshot](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App01/screenshot3.png)
### Screenshot 4
Screen shots showing that the outstanding features are working

![Screenshot](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App01/screenshot4.png)
## Feature Testing
### Unit Testing (50% of Testing)

![Unit Testing](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App01/unitTests.png)
### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | Miles = 2.0 | 10560 | 2 Miles is 10560 Feet | |
| 02 | Feet to Miles | Feet = 10560 | 2.0 | 10560 Feet is 2 Miles | |
| 03 | Miles to Metres | Miles = 3.0 | 4828.019 | 3 Miles is 4828.019 Metres | |
| 04 | Metres to Feet| Metres = 10 | 32.0841 | 10 Metres is 32.0841 Feet | |
| 05 | Feet to Centimetres | Feet = 12 | 365.76 | 12 Feet is 365.76 Centimetres | |
| 06 | Centimetres to Inches | Centimetres = 123 | 48.425223 | 123 Centimetres is 48.425223 Inches | |

![Unit Testing](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App01/unitTests.png)
![Unit Testing](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App01/test2.png)
![Unit Testing](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App01/test3.png)
![Unit Testing](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App01/test4.png)
![Unit Testing](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App01/test5.png)
![Unit Testing](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App01/test6.png)

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | Inches = 15in | Error Message & Repeat| Number is Invalid - Try Again. Prompts User for Choice | |
| 02 | Invalid distance | Kilometres = -25 | Error Message & Repeat | -25 Kilometres is -984252.5 Inches | Completed the Conversion using Negative Numbers |
| 03 | Invalid unit choice | Choice = 10 | Error Message & Repeat | Number must be between 1 and 6. Prompts User for Choice | |

![Unit Testing](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App01/test7.png)
![Unit Testing](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App01/test8.png)
![Unit Testing](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App01/test9.png)

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation