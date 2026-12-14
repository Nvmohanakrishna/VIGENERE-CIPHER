## NAME: N V MOHANA KRISHNA
## REG: 212224100039
# VIGENERE-CIPHER
## EX. NO: 4
 

## IMPLEMETATION OF VIGENERE CIPHER
 

## AIM:

To implement the Vigenere Cipher substitution technique using C program.

## DESCRIPTION:

To encrypt, a table of alphabets can be used, termed a tabula recta, Vigenère square,or Vigenère table. It consists of the alphabet written out 26 times in differnt rows, each
 
alphabet shifted cyclically to the left compared to the previous alphabet, corresponding to the 26 possible Caesar ciphers. At different points in the encryption process, the cipher uses adifferent alphabet from one of the rows. The alphabet used at each point repeating keyword.depends on a Each row starts with a key letter. The remainder of the row holds the letters A to Z. Although there are 26 key rows shown, you will only use as many keys as there are unique letters in the key string, here just 5 keys, {L, E, M, O, N}. For successive letters of the message, we are going to take successive letters of the key string, and encipher each message letter using its corresponding key row. Choose the next letter of the key, go along that row to find the column heading that	atches the message character; the letter at the intersection of
[key-row, msg-col] is the enciphered letter.


## ALGORITHM:

STEP-1: Arrange the alphabets in row and column of a 26*26 matrix.
STEP-2: Circulate the alphabets in each row to position left such that the first letter is attached to last.
STEP-3: Repeat this process for all 26 rows and construct the final key matrix.
STEP-4: The keyword and the plain text is read from the user.
STEP-5: The characters in the keyword are repeated sequentially so as to match with that of the plain text.
STEP-6: Pick the first letter of the plain text and that of the keyword as the row indices and column indices respectively.
STEP-7: The junction character where these two meet forms the cipher character.
STEP-8: Repeat the above steps to generate the entire cipher text.


## PROGRAM
```
#include <stdio.h>
#include <string.h>

#define MAX_TEXT 1000
#define ALPHABET_SIZE 26

static int is_ascii_letter(char ch)
{
	return (ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z');
}

static int letter_index(char ch)
{
	if (ch >= 'a' && ch <= 'z')
		ch = (char)(ch - 'a' + 'A');
	return ch - 'A';
}

int main(void)
{
	char plaintext[MAX_TEXT];
	char keyword[MAX_TEXT];
	char table[ALPHABET_SIZE][ALPHABET_SIZE];
	size_t key_length, key_position = 0;

	printf("Enter plaintext: ");
	if (fgets(plaintext, sizeof plaintext, stdin) == NULL) {
		fprintf(stderr, "Error reading plaintext.\n");
		return 1;
	}
	plaintext[strcspn(plaintext, "\n")] = '\0';

	printf("Enter keyword: ");
	if (fgets(keyword, sizeof keyword, stdin) == NULL) {
		fprintf(stderr, "Error reading keyword.\n");
		return 1;
	}
	keyword[strcspn(keyword, "\n")] = '\0';
	key_length = strlen(keyword);

	if (key_length == 0) {
		fprintf(stderr, "Keyword must not be empty.\n");
		return 1;
	}
	for (size_t i = 0; i < key_length; ++i) {
		if (!is_ascii_letter(keyword[i])) {
			fprintf(stderr, "Keyword must contain letters A-Z only.\n");
			return 1;
		}
	}

	/* Build the Vigenere table: each row is shifted by its key letter. */
	for (int row = 0; row < ALPHABET_SIZE; ++row) {
		for (int column = 0; column < ALPHABET_SIZE; ++column)
			table[row][column] = (char)('A' + (row + column) % ALPHABET_SIZE);
	}

	printf("Ciphertext: ");
	for (size_t i = 0; plaintext[i] != '\0'; ++i) {
		char ch = plaintext[i];
		if (is_ascii_letter(ch)) {
			int row = letter_index(keyword[key_position % key_length]);
			int column = letter_index(ch);
			char encrypted = table[row][column];

			if (ch >= 'a' && ch <= 'z')
				encrypted = (char)(encrypted - 'A' + 'a');
			putchar(encrypted);
			++key_position;
		} else {
			putchar(ch);
		}
	}
	putchar('\n');

	return 0;
}

```
## OUTPUT
<img width="727" height="217" alt="image" src="https://github.com/user-attachments/assets/6ae78877-9729-4d97-83ca-b5bbd5f74de4" />

## RESULT
In conclusion, the Vigenere cipher implementation using C was executed successfully.
