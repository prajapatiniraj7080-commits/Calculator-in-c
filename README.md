# Calculator-in-c
/*It is calculator made using of c programming language*/
#include <stdio.h>

int main()
{
    int num1, num2, answer;
    char symbol;

    printf("=== Simple Calculator by Niraj (Improved) ===\n");

    while (1)
    {
        printf("\nChoose operation: +  -  *  /  %%\n(Press 'q' to exit)\nEnter your symbol: ");
        scanf(" %c", &symbol); // note the space before %c to skip whitespace

        if (symbol == 'q' || symbol == 'Q') {
            printf("Exiting calculator. Bye!\n");
            break;
        }

        if (symbol == '+' || symbol == '-' || symbol == '*' || symbol == '/' || symbol == '%')
        {
            // First number input
            printf("Enter your first number: ");
            if (scanf("%d", &num1) != 1) {
                printf("Invalid input for first number. Please try again.\n");
                while (getchar() != '\n'); // clear input buffer
                continue;
            }

            // Second number input
            printf("Enter your second number: ");
            if (scanf("%d", &num2) != 1) {
                printf("Invalid input for second number. Please try again.\n");
                while (getchar() != '\n'); // clear input buffer
                continue;
            }

            // Perform selected operation
            switch (symbol)
            {
                case '+':
                    answer = num1 + num2;
                    printf("Answer: %d\n", answer);
                    break;

                case '-':
                    answer = num1 - num2;
                    printf("Answer: %d\n", answer);
                    break;

                case '*':
                    answer = num1 * num2;
                    printf("Answer: %d\n", answer);
                    break;

                case '/':
                    if (num2 == 0) {
                        printf("Error: Division by zero is not allowed.\n");
                    } else {
                        // showing float result for division
                        float res = (float)num1 / (float)num2;
                        printf("Answer: %.6f\n", res);
                    }
                    break;

                case '%':
                    if (num2 == 0) {
                        printf("Error: Modulo by zero is not allowed.\n");
                    } else {
                        answer = num1 % num2;
                        printf("Answer: %d\n", answer);
                    }
                    break;
            } // end switch
        }
        else
        {
            printf("Invalid selection!! TRY AGAIN\n");
            // clear any leftover input until newline
            while (getchar() != '\n');
        }
    } // end while

    return 0;
}
