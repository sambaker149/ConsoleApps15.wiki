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
![Web Screenshot](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App02/web1.png)
![Web Screenshot](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App02/web2.png)
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Min Underweight Imperial | Height = 5'4", Weight = 100lb | BMI = 17 | BMI is 17, Underweight Range |  |
| 02 | Min Underweight Metric | Height = 162.5cm , Weight = 45.5kg | BMI = 17 | BMI is 17, Underweight Range |  |
| 03 | Max Underweight Imperial | Height = 5'4", Weight = 105lb | BMI = 18 | BMI is 18, Underweight Range |  |
| 04 | Max Underweight Metric | Height = 162.5cm , Weight = 47.1kg | BMI = 18 | BMI is 18, Underweight Range |  |
| 05 | Min Normal Imperial | Height = 5'4", Weight = 110lb| BMI = 18 | BMI is 18, Normal Range |  |
| 06 | Min Normal Metric | Height = 162.5cm , Weight = 50kg | BMI = 18 | BMI is 18, Normal Range |  |
| 07 | Max Normal Imperial | Height = 5'4", Weight = 145lb | BMI = 24 | BMI is 24, Normal Range |  |
| 08 | Max Normal Metric | Height = 162.5cm , Weight = 65.9kg | BMI = 24 | BMI is 24, Normal Range |  |
| 09 | Min Overweight Imperial | Height = 5'4", Weight = 150lb| BMI = 25 | BMI is 25, Overweight Range |  |
| 10 | Min Overweight Metric | Height = 162.5cm , Weight = 68.2kg | BMI = 18 | BMI is 25, Overweight Range |  |
| 11 | Max Overweight Imperial | Height = 5'4", Weight = 170lb | BMI = 29 | BMI is 29, Overweight  Range |  |
| 12 | Max Overweight Metric | Height = 162.5cm , Weight = 77.3kg | BMI = 29 | BMI is 29, Overweight Range |  |
| 13 | Min Obese Cl1 Imperial | Height = 5'4", Weight = 180lb | BMI = 30 | BMI is 30, Obese Cl1 Range |  |
| 14 | Min Obese Cl1 Metric | Height = 162.5cm , Weight = 88.8kg | BMI = 30 | BMI is 30, Obese Cl1 Range |  |
| 15 | Max Obese Cl1 Imperial | Height = 5'4", Weight = 200lb | BMI = 34 | BMI is 34, Obese Cl1 Range |  |
| 16 | Max Obese Cl1 Metric | Height = 162.5cm , Weight = 90.9kg | BMI = 34 | BMI is 34, Obese Cl1 Range |  |
| 17 | Min Obese Cl2 Imperial | Height = 5'4", Weight = 205lb| BMI = 35 | BMI is 35, Obese Cl2 Range |  |
| 18 | Min Obese Cl2 Metric | Height = 162.5cm , Weight = 93.2kg | BMI = 35 | BMI is 35, Obese Cl2 Range |  |
| 19 | Max Obese Cl2 Imperial | Height = 5'4", Weight = 210lb | BMI = 36 | BMI is 36, Obese Cl2  Range |  |
| 20 | Max Obese Cl2  Metric | Height = 162.5cm , Weight = 95.5kg | BMI = 36 | BMI is 36, Obese Cl2 Range |  |
| 21 | Min Obese Cl3 Imperial | Height = 5'4", Weight = 215lb | BMI = 25 | BMI is 37, Obese Cl3 Range |  |
| 22 | Min Obese Cl3 Metric | Height = 162.5cm , Weight = 97.7kg | BMI = 18 | BMI is 37, Obese Cl3 Range |  |
| 23 | Min Obese Cl3 Imperial | Height = 5'4", Weight = 215lb | BMI = 25 | BMI is 37, Obese Cl3 Range |  |
| 24 | Min Obese Cl3 Metric | Height = 162.5cm , Weight = 97.7kg | BMI = 18 | BMI is 37, Obese Cl3 Range |  |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Addition of more detail on web front end
2. Add ability to convert between metric and imperial
3. Print more detailed instructions in introduction 
4. Addition of extra health information
5. Different colours to discern between different actions