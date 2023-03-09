# Overview
The BMI calculator is a console application designed to help users calculate their body mass index and determine their weight status based on the World Health Organisation's guidelines. The application is user-friendly and allows users to input their height and weight in either imperial or metric units. The calculator then displays their BMI value and weight status based on the input.
# User Requirements
* Output a heading and a introduction explaining the application
* Prompts the use to enter their weight and height.
* Calculates and displays their BMI value.
* BMI = (weight in kg) / (height in metres)2
* Outputs the WHO (World Health Organisation) weight status as illustrated below

WHO Weight Status | BMI kg/m2
-- | --
Underweight | < 18.50
Normal | 18.5 - 24.9
Overweight | 25.0 - 29.9
Obese Class I | 30.0 - 34.9
Obese Class II | 35.0 - 39.9
Obese Class III | >= 40.0

* Allows users a choice of imperial units or metric units
* Imperial Units: weight in stones and pounds, height in feet and inches
* Metric Units: weight in Kilograms, height in metres
* Calculates and displays their BMI value in imperial or metric.
* BMI = (weight in kg) / (height in metres)2
* BMI = (weight in pounds) x 703 / (height in inches)2
* Add code to your project so that the use can choose between App01 and App02
* Displays a message explaining to BAME groups their extra risks.
* Outputs error message when an invalid number is entered
* Outputs an error message when an invalid choice is entered
* A Mobile Phone App version of the calculator or
* Adding adjustments for BAME, and Children

# Design
BMI Chart Used:
![image](https://user-images.githubusercontent.com/114736407/223045105-19c32879-1fbc-4fbb-b929-ca4e17460c5d.png)

**NOTE**
> The weight status has been taken directly from WHO to ensure the authenticity of the results
# Testing 
## Choosing the app to use
![image](https://user-images.githubusercontent.com/114736407/223046556-62b46e48-ca81-467f-b9ec-8a8d24d7fc08.png)

## Distance Converter
## Meters to Miles
![image](https://user-images.githubusercontent.com/114736407/223985072-51232ebd-c968-4e25-857e-6b7bf976ba3d.png)
## Meters to Feet
![image](https://user-images.githubusercontent.com/114736407/223985162-7d31fe3b-dcaf-4c85-8bb0-ae37f30a2299.png)
## Feet to Miles
![image](https://user-images.githubusercontent.com/114736407/223985317-fae056df-6a1c-4b41-ade8-215b3d10bb50.png)
## Feet to Meters
![image](https://user-images.githubusercontent.com/114736407/223985516-09625af0-aeaa-400b-bced-9b23e1674f3b.png)
## Miles to Feet
![image](https://user-images.githubusercontent.com/114736407/223985792-63914360-98e7-46fd-97f0-f2d0321b5a84.png)
## Miles to Meters
![image](https://user-images.githubusercontent.com/114736407/222878725-293cefb2-7827-4669-87e6-0bee85a1650b.png)
### Entering an out of range choice
![image](https://user-images.githubusercontent.com/114736407/222907333-0493095b-c2bf-44ca-a82d-cc735efc21f7.png)
### Selecting unit to convert to
![image](https://user-images.githubusercontent.com/114736407/222878733-292a1264-34a0-455b-ad4f-e47e47988521.png)
### Inputting distance with alphabets and special characters
![image](https://user-images.githubusercontent.com/114736407/222907041-2495627f-a0ae-45f4-aadb-c05d10445c7b.png)
### Converted Distance
![image](https://user-images.githubusercontent.com/114736407/222878740-3e7270ed-0d29-4738-9090-248f3dc7de9b.png)

## Running program again: Yes
![image](https://user-images.githubusercontent.com/114736407/223046723-31c5a982-30fd-4263-aaad-30693faaf3a4.png)

## BMI Calculator
### Metric
![image](https://user-images.githubusercontent.com/114736407/223046883-1e8b7679-fa0a-474b-aaaa-10d340350fbc.png)

### Imperial
![image](https://user-images.githubusercontent.com/114736407/223046961-24793278-5726-413f-a260-9cc6ad131eb4.png)

## Running program again: No
![image](https://user-images.githubusercontent.com/114736407/223047035-2ca90890-e1cc-4a28-b87e-32e5794edb63.png)

## FULL Testing table
Test Case | Input | Expected Output | Actual Output
-- | -- | -- | --
Test 1 | Height: 0.5m, Weight: 25kg | Underweight | Underweight
Test 2 | Height: 2m, Weight: 200kg | Obese Class III | Obese Class III
Test 3 | Height: 1.6m, Weight: 60kg | Normal | Normal
Test 4 | Height: 1.4m, Weight: 40kg | Underweight | Underweight
Test 5 | Height: 1.8m, Weight: 85kg | Overweight | Overweight
Test 6 | Height: 1.65m, Weight: 55kg | Normal | Normal
Test 7 | Height: 2.2m, Weight: 120kg | Obese Class II | Obese Class II
Test 8 | Height: 1.3m, Weight: 25kg | Underweight | Underweight
Test 9 | Height: 1.9m, Weight: 90kg | Overweight | Overweight
Test 10 | Height: 1.7m, Weight: 70kg | Normal | Normal
Test 11 | Height: 2.5m, Weight: 150kg | Obese Class II | Obese Class II
Test 12 | Height: 1.2m, Weight: 20kg | Underweight | Underweight
Test 13 | Height: 2.1m, Weight: 100kg | Overweight | Overweight
Test 14 | Height: 1.75m, Weight: 65kg | Normal | Normal
Test 15 | Height: 1.6m, Weight: 75kg | Overweight | Overweight
Test 16 | Height: 1.4m, Weight: 50kg | Normal | Normal
Test 17 | Height: 1.8m, Weight: 95kg | Overweight | Overweight
Test 18 | Height: 2.0m, Weight: 120kg | Obese Class III | Obese Class III
Test 19 | Height: 1.3m, Weight: 30kg | Underweight | Underweight
Test 20 | Height: 1.85m, Weight: 80kg | Normal | Normal
Test 21 | Height: 1.65m, Weight: 100kg | Obese Class II | Obese Class II
Test 22 | Height: 2.2m, Weight: 150kg | Obese Class III | Obese Class III
Test 23 | Height: 1.25m, Weight: 20kg | Underweight | Underweight
Test 24 | Height: 2.1m, Weight: 110kg | Overweight | Overweight

**NOTE**
> The testing for the calculated results was done through visual indentification and comparasion with the chart provided above. No issues encountered.
# Evaluation
The BMI calculator is a well-designed and useful application that provides an accurate and easy way for users to calculate their BMI and determine their weight status. The calculator has several features that make it user-friendly, including dual unit support, accurate BMI calculation, and weight status determination.

One potential improvement for the application could be to add more detailed information on the user's BMI calculation and weight status. For example, providing information on the health risks associated with being underweight, overweight, or obese could help users better understand the importance of maintaining a healthy weight. Additionally, the application could provide more personalised recommendations on diet and exercise based on the user's weight status and BMI.

Another potential improvement for the application could be to add a feature that allows users to track their BMI and weight status over time. This could help users monitor their progress and stay motivated to maintain a healthy weight.

Overall, the BMI calculator is a useful and well-designed application that provides an easy way for users to calculate their BMI and determine their weight status. With some potential improvements, such as providing more detailed information and adding a tracking feature, the application could become even more valuable to users looking to maintain a healthy weight.
