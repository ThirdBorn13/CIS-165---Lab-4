# CIS-165---Lab-4
CIS 165 – Lab 4: C++ Averages and Ocean-Level Projections

Program 1: Average of Five Values

Program Plan

Create five separate double variables named value1, value2, value3, value4, and value5.

Assign the values 28, 32, 37, 24, and 33 to these variables.

Add all five variables together and store the result in a variable named sum.

Divide sum by 5 and store the result in a variable named average.

Use cout to display the sum and average with clear labels.

Program 2: Ocean-Level Projections

Program Plan

Create a named constant called ANNUAL_RATE with a value of 1.5, representing the annual ocean-level increase in millimeters.

Create three integer variables named years5, years7, and years10 to store the number of years.

Multiply the annual rate by each of the three year values.

Store the results in three separate double variables named increase5, increase7, and increase10.

Use cout to display the projected ocean-level increase after 5, 7, and 10 years in millimeters.

Testing

Expected Calculations

Average – Assigned Values

Sum = 28 + 32 + 37 + 24 + 33 = 154

Average = 154 / 5 = 30.8

Average – Changed Values

Sum = 10 + 15 + 20 + 25 + 32 = 102

Average = 102 / 5 = 20.4

Ocean Levels – Assigned Rate

5 years: 1.5 × 5 = 7.5 mm

7 years: 1.5 × 7 = 10.5 mm

10 years: 1.5 × 10 = 15 mm

Ocean Levels – Changed Rate

5 years: 2.3 × 5 = 11.5 mm

7 years: 2.3 × 7 = 16.1 mm

10 years: 2.3 × 10 = 23 mm

Testing Results

The following results were obtained during AI-assisted compilation and testing.

Program and test

Values used

Expected results

Actual results

Match or correction

Average – assigned values

28, 32, 37, 24, 33

Sum: 154, Average: 30.8

Sum: 154, Average: 30.8

Match, no corrections

Average – changed values

10, 15, 20, 25, 32

Sum: 102, Average: 20.4

Sum: 102, Average: 20.4

Match, no corrections

Ocean – assigned rate

1.5

7.5, 10.5, 15 mm

7.5, 10.5, 15 mm

Match, no corrections

Ocean – changed rate

2.3

11.5, 16.1, 23 mm

11.5, 16.1, 23 mm

Match, no corrections

All four AI-assisted tests matched the expected calculations. The assigned values and annual rate of 1.5 were restored in the final versions of both programs. Both programs were compiled and run separately without compiler warnings during AI-assisted testing.

Independent verification: [Record the results of your own tests and confirm that you restored the original values and completed the final runs.]

Code Explanations

1. Why should the five values and the average use the double data type?

The double data type allows variables to store numbers with decimal places. Although the five assigned values are whole numbers, their average is 30.8. If integers were used for both the sum and the division, the decimal portion could be lost. Using double also allows the program to work with decimal values if the original numbers are changed.

2. Trace the assigned values through sum and average.

The program first stores the five assigned values in separate variables. These values are then added together:

28 + 32 + 37 + 24 + 33 = 154

The result of 154 is stored in the variable sum. The program then divides sum by 5:

154 / 5 = 30.8

The result is stored in the variable average. Both variables are then displayed using cout.

3. Why should the average calculation divide the completed sum rather than only the final value?

The average needs to account for all five values. Division takes priority over addition in the order of operations. Therefore, if the five values were added together without parentheses and the last value was divided by 5, only the last value would be divided. Storing the completed sum first ensures that all five values are included in the average calculation.

4. Explain how the ocean-level calculations use the annual rate and number of years.

The program assumes that the ocean level increases by the same amount every year. To calculate the total increase over a certain period, the annual rate is multiplied by the number of years. For example, multiplying 1.5 by 7 gives a total increase of 10.5 millimeters after seven years. Each result is stored in a separate variable before being displayed.

5. Why is the annual ocean-level rate a good candidate for a named constant?

The annual rate is assumed to remain the same throughout the program, so there is no reason for it to change while the program is running. Declaring it as a constant prevents it from being accidentally changed. It also makes the program easier to update because the rate only needs to be changed in one place in the source code rather than in every calculation.

6. Why does the assignment require calculations to be stored before using cout?

Storing calculations in separate variables makes the code easier to read, understand, and debug. It separates the calculations from the output, making it easier to identify where an error has occurred. It also allows the results to be used again later in the program without having to repeat the calculations.

Compilation and Execution Instructions

Both programs must be compiled and run separately because they each contain their own main function.

Average Program

Compile using:

g++ -std=c++17 -Wall -Wextra average.cpp -o average

Run using:

./average

Expected output:

Sum: 154

Average: 30.8

Ocean-Level Program

Compile using:

g++ -std=c++17 -Wall -Wextra ocean_levels.cpp -o ocean_levels

Run using:

./ocean_levels

Expected output:

Ocean level increase after 5 years: 7.5 mm

Ocean level increase after 7 years: 10.5 mm

Ocean level increase after 10 years: 15 mm
