#include <stdio.h>
#include <string.h>
#include <ctype.h>

// Function declarations
void displayWord(char display[], int length);
int checkGuess(char secret[], char display[], char guess, int length);

int main() {
    char secret_word[] = "MENTOR";  // You can change this word if you like
    int length = strlen(secret_word);
    char display_word[length + 1];
    int lives = 6;  // Number of wrong guesses allowed
    char guess;
    int correct;
    int i;

    // Initialize the player's view with underscores
    for (i = 0; i < length; i++) {
        display_word[i] = '_';
    }
    display_word[length] = '\0';

    printf("Welcome to the Word Guessing Game!\n");
    printf("You have %d lives. Let's begin!\n\n", lives);

    // Main Game Loop
    while (lives > 0) {
        displayWord(display_word, length);
        printf("\nLives left: %d\n", lives);
        printf("Guess a letter: ");
        scanf(" %c", &guess);
        guess = toupper(guess); // convert to uppercase for consistency

        // Check if the guessed letter is in the secret word
        correct = checkGuess(secret_word, display_word, guess, length);

        if (correct == 0) {
            lives--;
            printf("Wrong guess! You lost a life.\n");
        } else {
            printf("Good job! You found a letter.\n");
        }

        // Check if player has guessed the full word
        if (strcmp(secret_word, display_word) == 0) {
            printf("\nCongratulations! You won!\n");
            printf("The secret word was: %s\n", secret_word);
            return 0;
        }

        printf("\n--------------------------------\n");
    }

    // If loop ends because player ran out of lives
    printf("\nGame Over! You lost all your lives.\n");
    printf("The secret word was: %s\n", secret_word);
    return 0;
}

// Function to display the current state of the guessed word
void displayWord(char display[], int length) {
    printf("Word: ");
    for (int i = 0; i < length; i++) {
        printf("%c ", display[i]);
    }
    printf("\n");
}

// Function to check if guessed letter exists in the secret word
int checkGuess(char secret[], char display[], char guess, int length) {
    int match = 0;
    for (int i = 0; i < length; i++) {
        if (secret[i] == guess && display[i] == '_') {
            display[i] = guess;
            match = 1;
        }
    }
    return match;
}
