<a name="readme-top"></a>

# 10 - Homework - Using characters to index arrays

This is the final homework of the semester.  The skill you practice here will be needed for your final programming assignment.
Purpose:

We will be using characters as indices and for our final programming assignment.  This homework is designed to familiarize you with using strings and the characters they contain to index into an array. 
Resources:

Two sample programs appear below, one is in Java one is in C++.  Choose ONE of the two for the rest of this assignment.   Both programs read input strings and count the number of occurrences of each character in the strings.  Both will accept multiple lines of input and will stop and print out the total character count when you enter an empty string as your input.  The program only counts the letters, and will ignore any other characters.  All letters are converted to upper case for counting.
What you need to do:

Both programs contain errors that will be identified by a compiler. You need to fix the errors and test the program. 

Sample output:

Please enter a string, press return to stop: the quick red fox jumps over the lazy brown dog

Please enter a string, press return to stop:

------------- The number of occurrences for each letter: --------------
 A -   1     B -   1     C -   1     D -   2     E -   4     F -   1     G -   1     H -   2
 I -   1     J -   1     K -   1     L -   1     M -   1     N -   1     O -   4     P -   1
 Q -   1     R -   3     S -   1     T -   2     U -   2     V -   1     W -   1     X -   1
 Y -   1     Z -   1

 
Turn-in:

The corrected code that runs according to the description above.

Java Program:  CountChars.java

Download CountChars.java 

C++ Program:  charidx.cpp

Download charidx.cpp 

 

Java code listing (including errors):

/* This is a Java  program to read in strings and count the number of 
 * occurrences of each letter of the alphabet.  Strings are read as long 
 * as the input is at least one character.
 */

import java.util.*;

public class CountChars {

public static void main(String args[]) {
	String theInput;
	int[] charCount = new int[26]; // count array auto initialized to zeros
	
	Scanner in = new Scanner(System.in);  // instantiate a scanner
	
	do {
		System.out.print("\nPlease enter a string, press return to stop: ");
		theInput = in.nextLine(); // get a line of input and store in a string
		countChar(theInput.touppercase(), charCount);  // count the characters
	} while(theInput.length() > 0);
	
	System.out.println();  // print a blank line
	outputCount(charCount);
	System.out.println() ;
	
}

public static void countChar(int counts[], string aString) {
// this funciton takes an array of character counts and a string and 
// counts the number of each letter occurence
	int i;
	
	for(i=0; i < aString.length(); i++) {
		if(Character.isLetter(aString.charAt(i)))
			counts[(int) aString.charAt(i) - 'A']++;
	}
} // end of function countChar


public static void outputCount(int counts[]) {
// This function prints the character count to the screen
	char i; // loop control variable
	
	System.out.printline(
		"------------- The number of occurrences for each letter: --------------");
	for (i='A'; i <= 'Z'; i++) {
		System.out.printf("%2c - %3d    ", i , counts[i-'A'] );
		if ((i - 64) % 8 == 0) System.out.printline();
	}
	System.out.printline();
}  // end of function outputCount

} // end of the class

 

C++ code listing  (including errors):

/* 
 * This program will read repeated lines of input until a zero length
 * string is entered.  It counts the number of occurrences for alphabetic 
 * characters in the string and outputs the counts.
 */
#include 
#include 
#include 
#include 

using namespace std;

void outputCount(int counts[]) {
// function to output character counts 
	char i; // loop control variable
	
	cout << "------------- The number of occurrences for each letter: --------------\n";
	for (i='A'; i <= 'Z'; i++) {
		cout << setw(2) << i << " - "  << setw(3) << counts[i-'A'] << "    ";
		if ( (i - 64) % 8 == 0) cout << endl;
	}
	cout << endl;
}


void countChars(int counts[], string inStr) {
// function to count the number of occurences of alphabetic characters in a string
	for(const char &c : inStr) { // for all characters in the string
		if (isalpha(c)) counts[toupper(c)-'A']++;  // increment the count 
	}
}


int main(int argc, char *argv[]) {
	string theInput = "";
	int charCount[26] = {0};
	
	do {
		cout << "\nPlease enter a string, press return to stop: ";
		getline(cin, theInput);  // input an entire line of text
		countChars(theInput, charCount); // use the function to count characters
	} while (theInput.length() > 0);  // if the entered string had no characters exit
	
	cout << endl;
	outputcount(charcount);  // output the character count
	cout << endl << endl;
	
	return 0;
}
 

--------------------------------------------------------------------------------------------------------------------------
== We're Using GitHub Under Protest ==

This project is currently hosted on GitHub.  This is not ideal; GitHub is a
proprietary, trade-secret system that is not Free and Open Souce Software
(FOSS).  We are deeply concerned about using a proprietary system like GitHub
to develop our FOSS project. I have a [website](https://bellKevin.me) where the
project contributors are actively discussing how we can move away from GitHub
in the long term.  We urge you to read about the [Give up GitHub](https://GiveUpGitHub.org) campaign 
from [the Software Freedom Conservancy](https://sfconservancy.org) to understand some of the reasons why GitHub is not 
a good place to host FOSS projects.

If you are a contributor who personally has already quit using GitHub, please
email me at **bellKevin@pm.me** for how to send us contributions without
using GitHub directly.

Any use of this project's code by GitHub Copilot, past or present, is done
without our permission.  We do not consent to GitHub's use of this project's
code in Copilot.

![Logo of the GiveUpGitHub campaign](https://sfconservancy.org/img/GiveUpGitHub.png)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
