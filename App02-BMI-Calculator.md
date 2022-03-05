# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
6. Allows users a choice of imperial units or metric units 
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.

**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
9. A Mobile Phone App version of the calculator or
10. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App02/activityDiagram.PNG)
### UML Class Diagram (10 Marks)
![Class Diagram](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App02/classDiagram.png)
## Testing
### Console Screen Shots
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

![Screenshot](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App02/Screenshot.png)  

### Web Screen Shots 
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 |  | Height = , Weight =  | BMI =  |  |  |
| 02 |  | Height = , Weight =  | BMI =  |  |  |
| 03 |  | Height = , Weight =  | BMI =  |  |  |
| 04 |  | Height = , Weight =  | BMI =  |  |  |
| 05 |  | Height = , Weight =  | BMI =  |  |  |
| 06 |  | Height = , Weight =  | BMI =  |  |  |
| 07 |  | Height = , Weight =  | BMI =  |  |  |
| 08 |  | Height = , Weight =  | BMI =  |  |  |
| 09 |  | Height = , Weight =  | BMI =  |  |  |
| 10 |  | Height = , Weight =  | BMI =  |  |  |
| 11 |  | Height = , Weight =  | BMI =  |  |  |
| 12 |  | Height = , Weight =  | BMI =  |  |  |
| 13 |  | Height = , Weight =  | BMI =  |  |  |
| 14 |  | Height = , Weight =  | BMI =  |  |  |
| 15 |  | Height = , Weight =  | BMI =  |  |  |
| 16 |  | Height = , Weight =  | BMI =  |  |  |
| 17 |  | Height = , Weight =  | BMI =  |  |  |
| 18 |  | Height = , Weight =  | BMI =  |  |  |
| 19 |  | Height = , Weight =  | BMI =  |  |  |
| 20 |  | Height = , Weight =  | BMI =  |  |  |
| 21 |  | Height = , Weight =  | BMI =  |  |  |
| 22 |  | Height = , Weight =  | BMI =  |  |  |
| 23 |  | Height = , Weight =  | BMI =  |  |  |
| 24 |  | Height = , Weight =  | BMI =  |  |  |

*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation