## Welcome to the Extreme Math Wiki!

Hello, and welcome to the **Extreme Math** wiki! This is your go-to source for all the detailed information about the game mechanics of **Extreme Math**.

***

### Why Does This Wiki Exist?

The purpose of this wiki is to provide comprehensive explanations of how the game generates equations and other essential details. Whether you're a player looking to understand the game better or someone interested in contributing, this wiki is here to help.

> [!NOTE]
> Contributions to our wiki pages are encouraged! We appreciate and welcome any improvements.

### How Does the Game Work?

Here's a step-by-step overview of how **Extreme Math** operates:

1. The game displays a menu (either TUI or GUI).
2. It waits for the user's input to select the type of equation they want to solve.
3. The game generates the equation and displays it, prompting the user for a response.
4. The user's answer is validated by comparing it to the correct answer stored in memory.
5. Depending on the user's answer, a message is displayed indicating whether they answered correctly or incorrectly.

### How Does the Game Generate Equations?

The game primarily generates two types of equations: **Simple Linear Equations** and **Advanced Linear Equations**. Additionally, it can generate **Quadratic Equations** for more advanced gameplay. Let's explore how each type of equation is generated.

#### Simple Linear Equations

The basic form of the equation is:

\[ ax + b = c \]

Here's how the numbers are generated:

- **`a`**: A random number between 1 and 10.
- **`b`**: A random number between 0 and 10.
- **`x`** (Correct Answer): A random number between -10 and 10.

**Example Equation:**

Given `a = 2`, `b = 5`, and `x = -5`, the equation becomes:

\[ 2x + 5 = c \]

To find `c`, use the formula:

\[ c = ax + b \]

Substituting the values:

\[ c = 2 \times (-5) + 5 = -10 + 5 = -5 \]

Thus, the generated equation is:

\[ 2x + 5 = -5 \]

This is how the game creates a solvable equation for the player.

#### Quadratic Equations

The standard form of a quadratic equation used in the game is:

\[ ax^2 + bx + c = d \]

Here’s how the game generates the coefficients and constants:

```cpp
void generateQuadraticEquation(int& a, int& b, int& c, int& d, int& correctAnswer) {
    logInformation(1, "Generating quadratic equation...");
    
    // Choose a random integer for the correctAnswer
    correctAnswer = getRandomNumber(1, 10);
    
    // Generate coefficients and constants for the quadratic equation
    a = getRandomNumber(1, 5);    // Smaller range for coefficients to simplify
    b = getRandomNumber(1, 5);
    c = getRandomNumber(1, 5);
    
    // Compute the value of d to ensure the equation is solvable
    d = a * correctAnswer * correctAnswer + b * correctAnswer + c;
    
    // Log the generated equation
    logInformation(1, "Generated equation: " + std::to_string(a) + "x^2 + " + std::to_string(b) + "x + " + std::to_string(c) + " = " + std::to_string(d));
}
```

**Explanation:**

1. **Choosing the Correct Answer (`correctAnswer`):**  
   The game starts by selecting a random integer between 1 and 10 as the `correctAnswer`.

2. **Generating Coefficients (`a`, `b`, `c`):**  
   The coefficients `a`, `b`, and `c` are randomly generated, with values ranging from 1 to 5.

3. **Calculating the Constant (`d`):**  
   The game computes `d` using the formula:  
   \[ d = a \times \text{{correctAnswer}}^2 + b \times \text{{correctAnswer}} + c \]  
   This formula ensures the equation is solvable.

4. **Example:**  
   Given `a = 2`, `b = 3`, `c = 4`, and `correctAnswer = 2`, the game calculates:  
   \[ d = 2 \times (2)^2 + 3 \times 2 + 4 = 18 \]  
   The resulting equation is:  
   \[ 2x^2 + 3x + 4 = 18 \]

#### Advanced Linear Equations

The form of the advanced linear equation used in the game is:

\[ ax + b = cx + d \]

Here’s how the game generates the coefficients and constants:

```cpp
void generateAdvancedLinearEquation(int& a, int& b, int& c, int& d, int& correctAnswer) {
    logInformation(1, "Generating advanced linear equation...");
    
    // Generate coefficients for the equation
    a = getRandomNumber(1, 10);    // Coefficient of x on the left side
    c = getRandomNumber(1, 10);    // Coefficient of x on the right side
    b = getRandomNumber(1, 20);    // Constant on the left side
    d = getRandomNumber(1, 20);    // Constant on the right side
    
    // Choose a random solution for x
    correctAnswer = getRandomNumber(1, 10);

    // Compute the value of the right side constant
    int leftSide = a * correctAnswer + b;
    d = leftSide - c * correctAnswer;
    
    // Log the generated equation
    logInformation(1, "Generated equation: " + std::to_string(a) + "x + " + std::to_string(b) + " = " + std::to_string(c) + "x + " + std::to_string(d) + ", Solution: " + std::to_string(correctAnswer));
}
```

**Explanation:**

1. **Generating Coefficients and Constants:**  
   The game generates the coefficients `a` and `c` for `x` on both sides, and the constants `b` and `d`.

2. **Choosing the Correct Answer (`correctAnswer`):**  
   A random integer between 1 and 10 is selected as the `correctAnswer`.

3. **Calculating the Right Side Constant (`d`):**  
   The game calculates `d` using:  
   \[ d = a \times \text{{correctAnswer}} + b - c \times \text{{correctAnswer}} \]  
   Ensuring the equation is balanced and solvable.

4. **Example:**  
   Given `a = 3`, `b = 7`, `c = 4`, and `correctAnswer = 2`, the game calculates:  
   \[ 3x + 7 = 4x + 5 \]

This method ensures that every advanced linear equation generated by the game is balanced and solvable, providing a unique challenge for players.