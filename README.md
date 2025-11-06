# multi-threading
Question 1: 
Do this question by implementing Runnable interface
Create a java program to read a paragraph of text data and create 2 threads namely word, vowel and do the following operations with 2 seconds' delay.
A. word thread display each word one by one.
B. vowel thread prints each vowel one by one.

Program
import java.util.*;

class WordThread implements Runnable {
String text;

WordThread(String t) {
text = t;
}

public void run() {
System.out.println("\nWord Thread:");
String[] words = text.split("\\s+");
for (String w : words) {
System.out.print(w + " ");
try {
Thread.sleep(2000); // 2-second delay between words
} catch (InterruptedException e) {
e.printStackTrace();
}
}
System.out.println("\nEnd of Word Thread.");
}
}

class VowelThread implements Runnable {
String text;

VowelThread(String t) {
text = t;
}

public void run() {
System.out.println("\nVowel Thread:");
for (char c : text.toCharArray()) {
if ("AEIOUaeiou".indexOf(c) != -1) {
System.out.print(c + " ");
try {
Thread.sleep(2000); // 2-second delay between vowels
} catch (InterruptedException e) {
e.printStackTrace();
}
}
}
System.out.println("\nEnd of Vowel Thread.");
}
}

public class WordVowel {
public static void main(String[] args) {
Scanner sc = new Scanner(System.in);
System.out.println("Enter a paragraph:");
String text = sc.nextLine();

Thread t1 = new Thread(new WordThread(text));
Thread t2 = new Thread(new VowelThread(text));

t1.start();
t2.start();
}
}

Question 2 : 
Do this question by extending Thread class.

Create a java program to read 10 numbers and store in an array create 3 threads namely even, odd and do the following operations with 2 seconds' delay
A. even thread display all the even numbers in the array.
B. odd thread display all the odd numbers in the array.

Program

import java.util.*;

class EvenThread extends Thread {
int[] arr;

EvenThread(int[] a) {
arr = a;
}

public void run() {
System.out.println("\nEven Thread:");
for (int n : arr) {
if (n % 2 == 0) {
System.out.print(n + " ");
try {
Thread.sleep(2000);
} catch (InterruptedException e) {
e.printStackTrace();
}
}
}
System.out.println("\nEnd of Even Thread.");
}
}

class OddThread extends Thread {
int[] arr;

OddThread(int[] a) {
arr = a;
}

public void run() {
System.out.println("\nOdd Thread:");
for (int n : arr) {
if (n % 2 != 0) {
System.out.print(n + " ");
try {
Thread.sleep(2000);
} catch (InterruptedException e) {
e.printStackTrace();
}
}
}
System.out.println("\nEnd of Odd Thread.");
}
}

public class EvenOdd {
public static void main(String[] args) {
Scanner sc = new Scanner(System.in);
int[] numbers = new int[10];
System.out.println("Enter 10 numbers:");
for (int i = 0; i < 10; i++) {
numbers[i] = sc.nextInt();
}

EvenThread even = new EvenThread(numbers);
OddThread odd = new OddThread(numbers);

even.start();
odd.start();
}
}


Question 3 : 
Do this question by either extending Thread class or implementing Runnable interface.

Create a java program to read a number as input and create 2 threads namely table, divisor and do the following operations with 2 seconds' delay.
A. table thread display the line of multiplication table(1 to 10)
B. divisor thread prints all the factors of that number

Program
import java.util.*;

class TableThread extends Thread {
int num;

TableThread(int n) {
num = n;
}

public void run() {
System.out.println("\nTable Thread:");
for (int i = 1; i <= 10; i++) {
System.out.println(num + " x " + i + " = " + (num * i));
try {
Thread.sleep(2000);
} catch (InterruptedException e) {
e.printStackTrace();
}
}
System.out.println("End of Table Thread.");
}
}

class DivisorThread extends Thread {
int num;

DivisorThread(int n) {
num = n;
}

public void run() {
System.out.println("\nDivisor Thread:");
System.out.print("Factors of " + num + ": ");
for (int i = 1; i <= num; i++) {
if (num % i == 0) {
System.out.print(i + " ");
try {
Thread.sleep(2000);
} catch (InterruptedException e) {
e.printStackTrace();
}
}
}
System.out.println("\nEnd of Divisor Thread.");
}
}

public class TableDivisor {
public static void main(String[] args) {
Scanner sc = new Scanner(System.in);
System.out.print("Enter a number: ");
int num = sc.nextInt();

TableThread table = new TableThread(num);
DivisorThread divisor = new DivisorThread(num);

table.start();
divisor.start();
}
}
