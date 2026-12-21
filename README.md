# BMI & Calorie Calculator

[Open the calculator](https://erkansoftwaredeveloper.github.io/bmi_calorie_calculator/)

Enter your height, weight, age, sex and activity level, then select **Calculate Everything**. The page shows BMI, estimated energy needs and a macronutrient breakdown for the selected goal. Drag the 3D figure to rotate it.

## Run locally

Open [index.html](index.html) in a browser. The form, calculations and rendering code live in that file. No build step is required. The page loads Three.js r128 and fonts from external services.

## Implementation

- `calcBMI` converts height from centimetres to metres before calculating BMI.
- `calcBMR` uses the Mifflin–St Jeor equation. The activity factor scales that estimate to daily energy expenditure.
- `calcMacros` splits a calorie target across protein, fat and carbohydrates.

The figure is illustrative. The estimates are for educational use and do not provide medical advice.

## Demo

![Calculator inputs, results and interactive 3D figure](https://github.com/user-attachments/assets/ff11b1ac-f1b0-4033-ac77-c721ba186485)

## License

This project is intended for **educational and personal use only**.
Not for commercial use.
