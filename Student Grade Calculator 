import java.util.Scanner;

public class StudentGradeCalculator {

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        System.out.println("===== Student Grade Calculator =====");

        System.out.print("Enter student name: ");
        String name = scanner.nextLine();

        System.out.print("Enter marks for Subject 1: ");
        double mark1 = scanner.nextDouble();

        System.out.print("Enter marks for Subject 2: ");
        double mark2 = scanner.nextDouble();

        System.out.print("Enter marks for Subject 3: ");
        double mark3 = scanner.nextDouble();

        double total = mark1 + mark2 + mark3;
        double average = total / 3;

        char grade;

        if (average >= 90) {
            grade = 'A';
        } else if (average >= 80) {
            grade = 'B';
        } else if (average >= 70) {
            grade = 'C';
        } else if (average >= 60) {
            grade = 'D';
        } else {
            grade = 'F';
        }

        System.out.println("\n===== Result =====");
        System.out.println("Student Name: " + name);
        System.out.println("Total Marks: " + total);
        System.out.println("Average: " + average);
        System.out.println("Grade: " + grade);

        scanner.close();
    }
}