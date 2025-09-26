# NumberGuessingGame
NumberGuessingGame
🚀 Features
- Random number generation between 1 and 10
- User input via console
- Three attempts to guess the correct number
- Feedback after each guess
- Displays the correct number if all attempts are used

🧠 How It Works
- The program generates a random number between 1 and 10.
- The user is prompted to guess the number.
- The user has 3 attempts:
- If the guess is correct, the game congratulates the user and ends.
- If the guess is incorrect, the game encourages another try (if attempts remain).
- After 3 failed attempts, the correct number is revealed.

🛠 Requirements
- Java Development Kit (JDK) 8 or higher
- Terminal or IDE that supports Java execution

📥 How to Run
- Clone or download the repository.
- Navigate to the project directory.
- Compile the program:
javac day7/NumberGuessingGame.java
- Run the program:
java day7.NumberGuessingGame


📝 Notes
- The random number is generated using Math.random() and cast to an integer between 1 and 10.
- The game can be enhanced by:
- Allowing the user to set the number of attempts
- Providing hints (e.g., "Too high" or "Too low")
- Adding a replay option
