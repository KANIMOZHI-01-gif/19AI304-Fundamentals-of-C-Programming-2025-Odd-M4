# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M4
# IAPR-4- Module 4 - FoC
## 7. Implementation of Functions.
## 8. Implementation of passing parameters.
# Ex.No:16
  Implement a C program to read a date in the format DD/MM/YYYY and determine whether the entered date is valid. The program should check the correctness of the day, month, and year, including leap year calculations for February.
# Date : 
# Aim:
 To implement a C program that validates a user-entered date using a function without parameters and without return value, ensuring the correctness of day, month, year, and leap year conditions.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
### Call the function `validateDate()`.
### Inside `validateDate()` function:
### Step 4: 
  Declare variables `dd`, `mm`, and `yy`.
### Step 5: 
  Ask the user to enter a date in `DD/MM/YYYY` format.
### Step 6: 
  Read the date values using `scanf`.
### Step 7: 
  Check if the year is between **1900 and 9999**.
 - If the year is invalid, display **"Year is not valid"** and stop further checks.
### Step 8: 
  Check if the month is between **1 and 12**.
- If the month is invalid, display **"Month is not valid"** and stop further checks.
### Step 9: 
  If the month has **31 days**, check if the day is between **1 and 31**.
### Step 10: 
  If the month has **30 days**, check if the day is between **1 and 30**.
### Step 11: 
  If the month is **February**:
  - Check if the day is between **1 and 28**, or if the day is **29**, verify if it's a **leap year**.
### Step 12: 
  If any valid condition is satisfied, display **"Date is valid."**
### Step 13: 
  Otherwise, display **"Date is invalid."**
### Step 14: 
  Stop
# Program:
#include <stdio.h>

// Function declaration: no parameters and no return value
void validateDate(void);

int main() {
    // Call the function
    validateDate();
    return 0;
}

// Function definition
void validateDate(void) {
    int day, month, year;
    int maxDays;
    int isValid = 1;

    // 1. Input the date inside the function
    printf("Enter date (DD MM YYYY): ");
    if (scanf("%d %d %d", &day, &month, &year) != 3) {
        printf("Invalid input format.\n");
        return;
    }

    // 2. Validate year and month ranges
    if (year < 1 || month < 1 || month > 12 || day < 1) {
        isValid = 0;
    } else {
        // 3. Determine maximum days in the given month
        if (month == 2) {
            // Leap year check: divisible by 400, OR divisible by 4 and not 100
            if ((year % 400 == 0) || (year % 4 == 0 && year % 100 != 0)) {
                maxDays = 29;
            } else {
                maxDays = 28;
            }
        } else if (month == 4 || month == 6 || month == 9 || month == 11) {
            maxDays = 30;
        } else {
            maxDays = 31;
        }

        // 4. Validate the day against the month's maximum days
        if (day > maxDays) {
            isValid = 0;
        }
    }

    // 5. Display the validation result
    if (isValid) {
        printf("%02d/%02d/%04d is a VALID date.\n", day, month, year);
    } else {
        printf("%02d/%02d/%04d is an INVALID date.\n", day, month, year);
    }
}

# Output:
<img width="1377" height="707" alt="image" src="https://github.com/user-attachments/assets/54b69d87-ad03-43ab-bedd-2346a4dd0cb5" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M4
# IAPR-4- Module 4 - FoC
# Ex.No:17
  Develop a C program to read two numbers from the user and determine the maximum and minimum values. Use user-defined functions with arguments and return values—one function to find the maximum (max()) and another to find the minimum (min()).
# Date : 
# Aim:
 To develop a C program that uses functions with parameters and return values to compute and display the maximum and minimum of two user-entered numbers.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare variables `num1`, `num2`, `maximum`, and `minimum`.
### Step 4: 
  Ask the user to enter two numbers.
### Step 5: 
  Read the numbers using `scanf`.
### Step 6: 
  Call the function `max(num1, num2)`.
### Step 7: 
  Inside function `max(num1, num2)`:
- **Step 7.1:** Receive two integer arguments.  
- **Step 7.2:** Compare the two numbers.  
- **Step 7.3:** If `num1 > num2`, return `num1`.  
- **Step 7.4:** Otherwise, return `num2`.
### Step 8: 
  Store the returned value in `maximum`.
### Step 9: 
  Call the function `min(num1, num2)`.
### Step 10: 
  Inside function `min(num1, num2)`:
- **Step 10.1:** Receive two integer arguments.  
- **Step 10.2:** Compare the two numbers.  
- **Step 10.3:** If `num1 > num2`, return `num2`.  
- **Step 10.4:** Otherwise, return `num1`.
### Step 11: 
  Store the returned value in `minimum`.
### Step 12: 
  Display the returned maximum and minimum values.
### Step 13: 
  Stop
# Program:
#include <stdio.h>

// Function declarations: take two integer parameters and return an integer
int findMax(int a, int b);
int findMin(int a, int b);

int main() {
    int num1, num2, maxVal, minVal;

    // 1. Input two numbers from the user
    printf("Enter two integers: ");
    scanf("%d %d", &num1, &num2);

    // 2. Call the functions and store their return values
    maxVal = findMax(num1, num2);
    minVal = findMin(num1, num2);

    // 3. Display the results
    printf("Maximum: %d\n", maxVal);
    printf("Minimum: %d\n", minVal);

    return 0;
}

// Function to return the greater of two numbers
int findMax(int a, int b) {
    if (a > b) {
        return a;
    } else {
        return b;
    }
}

// Function to return the smaller of two numbers
int findMin(int a, int b) {
    if (a < b) {
        return a;
    } else {
        return b;
    }
}

# Output:
<img width="1281" height="717" alt="image" src="https://github.com/user-attachments/assets/888fdb99-3824-49f7-9d7d-bfb1072db6c8" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M4
# IAPR-4- Module 4 - FoC
# Ex.No:18
  Develop a C program to convert temperatures between Celsius and Fahrenheit: Convert Celsius to Fahrenheit using a function that returns the converted value. Convert Fahrenheit to Celsius using another function that returns the converted value. Display the results in the main() function.
# Date : 
# Aim:
 To develop a C program that converts temperatures between Celsius and Fahrenheit using functions with return values.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.  
### Step 3:
 Declare function prototypes:
 - `float celtof();`  
 - `float ftocel();`
### Step 4: 
  Enter the `main()` function.
### Step 5:
  Call the `celtof()` function to convert Celsius to Fahrenheit.
### Step 6: 
  Inside `celtof()` function:
 - Declare float variables `C` and `F`.  
 - Display the message: **"Enter the temperature in Celsius"**.  
 - Read the value of `C` from the user.  
 - Calculate Fahrenheit using the formula: `F = (C * 9 / 5) + 32`.  
 - Return `F` to `main()`.
### Step 7: 
  Print the returned Fahrenheit value in `main()`.
### Step 8: 
  Call the `ftocel()` function to convert Fahrenheit to Celsius.
### Step 9: 
  Inside `ftocel()` function:
 - Declare float variables `f` and `celsius`.  
 - Display the message: **"Enter the temperature in Fahrenheit"**.  
 - Read the value of `f` from the user.  
 - Calculate Celsius using the formula: `celsius = (f - 32) * 5 / 9`.  
 - Return `celsius` to `main()`.
### Step 10: 
 Print the returned Celsius value in `main()`.
### Step 11: 
 Stop
# Program:
#include <stdio.h>

// Function declarations: take a double parameter and return a double
double celsiusToFahrenheit(double celsius);
double fahrenheitToCelsius(double fahrenheit);

int main() {
    int choice;
    double temp, convertedTemp;

    // 1. Display conversion menu
    printf("Temperature Converter\n");
    printf("1. Celsius to Fahrenheit\n");
    printf("2. Fahrenheit to Celsius\n");
    printf("Enter your choice (1 or 2): ");
    scanf("%d", &choice);

    // 2. Process choice and call the corresponding function
    if (choice == 1) {
        printf("Enter temperature in Celsius: ");
        scanf("%lf", &temp);
        convertedTemp = celsiusToFahrenheit(temp);
        printf("%.2lf °C = %.2lf °F\n", temp, convertedTemp);
    } else if (choice == 2) {
        printf("Enter temperature in Fahrenheit: ");
        scanf("%lf", &temp);
        convertedTemp = fahrenheitToCelsius(temp);
        printf("%.2lf °F = %.2lf °C\n", temp, convertedTemp);
    } else {
        printf("Invalid choice. Please enter 1 or 2.\n");
    }

    return 0;
}

// Function to convert Celsius to Fahrenheit
double celsiusToFahrenheit(double celsius) {
    return (celsius * 9.0 / 5.0) + 32.0;
}

// Function to convert Fahrenheit to Celsius
double fahrenheitToCelsius(double fahrenheit) {
    return (fahrenheit - 32.0) * 5.0 / 9.0;
}

# Output:
<img width="1275" height="702" alt="image" src="https://github.com/user-attachments/assets/1688db6a-0cee-48ec-ab3e-49f0a2b171aa" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

 
# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M4
# IAPR-4- Module 4 - FoC
# Ex.No:19
  Build a C program to print the elements of a given 4×4 matrix in spiral order starting from the top-left element and moving clockwise,using a user-defined parameterized function without return spiralPrint().
# Date : 
# Aim:
 To build a C program to display the elements of a 2D array in spiral form, traversing the outer elements first and then moving inward in a clockwise direction, using a user-defined parameterized function without return spiralPrint().
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.  
### Step 3: 
  Define constants `R` and `C` for the number of rows and columns in the matrix.
### Step 4: 
  Declare a function `spiralPrint(int m, int n, int a[R][C])` to print the matrix in spiral order.
### Step 5: 
  Inside `spiralPrint()` function:
 - Initialize variables:  
   - `k = 0` → starting row index  
   - `l = 0` → starting column index  
   - `m` → ending row index  
   - `n` → ending column index  
 - Repeat the following while `k < m` and `l < n`:
   - a. **Print the top row from left to right**:  
     - Loop from column `l` to `n-1` and print `a[k][i]`.  
     - Increment `k`.       
   - b. **Print the last column from top to bottom**:  
     - Loop from row `k` to `m-1` and print `a[i][n-1]`.  
     - Decrement `n`.       
   - c. **If `k < m`, print the bottom row from right to left**:  
     - Loop from column `n-1` to `l` and print `a[m-1][i]`.  
     - Decrement `m`.       
   - d. **If `l < n`, print the first column from bottom to top**:  
     - Loop from row `m-1` to `k` and print `a[i][l]`.  
     - Increment `l`.
### Step 6: 
  In the `main()` function:
- Declare and initialize a 4×4 matrix `a`.  
- Call `spiralPrint(R, C, a)` to print the elements in spiral order.
### Step 7: 
  Stop
# Program:
#include <stdio.h>

// Function declaration: takes dimensions and the 2D array, returns nothing
void spiralPrint(int rows, int cols, int arr[50][50]);

int main() {
    int rows, cols;
    int matrix[50][50];

    // 1. Input matrix dimensions
    printf("Enter number of rows and columns: ");
    scanf("%d %d", &rows, &cols);

    // 2. Input matrix elements
    printf("Enter the elements of the matrix:\n");
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            scanf("%d", &matrix[i][j]);
        }
    }

    // 3. Call the user-defined function to print in spiral order
    printf("Spiral Order: ");
    spiralPrint(rows, cols, matrix);

    return 0;
}

// Function definition: traverses and prints the 2D array in clockwise spiral order
void spiralPrint(int rows, int cols, int arr[50][50]) {
    int top = 0, bottom = rows - 1;
    int left = 0, right = cols - 1;

    while (top <= bottom && left <= right) {
        // 1. Traverse the top row from left to right
        for (int i = left; i <= right; i++) {
            printf("%d ", arr[top][i]);
        }
        top++; // Move the top boundary down

        // 2. Traverse the rightmost column from top to bottom
        for (int i = top; i <= bottom; i++) {
            printf("%d ", arr[i][right]);
        }
        right--; // Move the right boundary left

        // 3. Traverse the bottom row from right to left (if a row remains)
        if (top <= bottom) {
            for (int i = right; i >= left; i--) {
                printf("%d ", arr[bottom][i]);
            }
            bottom--; // Move the bottom boundary up
        }

        // 4. Traverse the leftmost column from bottom to top (if a column remains)
        if (left <= right) {
            for (int i = bottom; i >= top; i--) {
                printf("%d ", arr[i][left]);
            }
            left++; // Move the left boundary right
        }
    }
    printf("\n");
}

# Output:
<img width="1342" height="761" alt="image" src="https://github.com/user-attachments/assets/e2bc2486-d746-4493-b50f-93fa4b0a4929" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M4
# IAPR-4- Module 4 - FoC
# Ex.No:20
  Build a C program to convert a string such that the first and last characters, as well as the characters before and after each space, are converted to uppercase. Implement this using a user-defined parameterized function without return.
# Date : 
# Aim:
To build a C program to convert a string as described above, using a user-defined parameterized function without return convertFirstCLastC(char str[]).
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.  
### Step 3: 
  Declare a user-defined void function `convertFirstCLastC(char str[])` that takes the string as a parameter.
### Step 4: 
 Inside `convertFirstCLastC(char str[])` function:
 - Find the length of the string `len`.  
 - Convert the first character `str[0]` to uppercase.  
 - Loop through the string from index `1` to `len-2`:  
   - If a character is a space, capitalize the character before and after it.  
 - Convert the last character `str[len-1]` to uppercase.
### Step 5: 
 In `main()` function:
 - Declare a string `str[100]`.  
 - Read the input string from the user.  
 - Call the function `convertFirstCLastC(char str[])`.  
 - Print the modified string.
### Step 6: 
 Stop
# Program:
#include <stdio.h>
#include <string.h>
#include <ctype.h>

// Function declaration: parameterized void function
void convertFirstCLastC(char str[]);

int main() {
    char str[200];

    // 1. Input the string
    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    // Remove the trailing newline character added by fgets
    str[strcspn(str, "\n")] = '\0';

    // 2. Call the user-defined function to modify the string in place
    convertFirstCLastC(str);

    // 3. Display the modified string
    printf("Converted string: %s\n", str);

    return 0;
}

// Function definition: capitalizes the first and last letter of each word
void convertFirstCLastC(char str[]) {
    int length = strlen(str);

    for (int i = 0; i < length; i++) {
        // Check if current character is the first letter of a word
        if (i == 0 || str[i - 1] == ' ') {
            str[i] = toupper((unsigned char)str[i]);
        }

        // Check if current character is the last letter of a word
        if (i == length - 1 || str[i + 1] == ' ') {
            str[i] = toupper((unsigned char)str[i]);
        }
    }
}

# Output:
<img width="1405" height="751" alt="image" src="https://github.com/user-attachments/assets/588c5d93-507d-4616-821f-08d6a8dd0438" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

