1. Write a class MathOperations with a method Multiply. Overload it for two doubles and
three doubles.

Code:
using System;
class MathOperations
{
    public double Multiply(double a, double b)
    {
        return a * b;
    }
    public double Multiply(double a, double b, double c)
    {
        return a * b * c;
    }
    static void Main()
    {
        MathOperations m = new MathOperations();
        Console.WriteLine("Multiply 2 numbers: " + m.Multiply(2.5, 3.5));
        Console.WriteLine("Multiply 3 numbers: " + m.Multiply(2.5, 3.5, 4.0));
    }
}
Output:   <img width="488" height="127" alt="image" src="https://github.com/user-attachments/assets/82fb9193-2e42-47c3-bbc2-ecbf285dfe02" />

  

2. Create a class Bank with a method Deposit and overload it so that it can deposit both an
integer amount and a double amount. The class should maintain a Balance property to
store the current account balance, and after each deposit, it should display the updated
balance.

Code:
using System;
class Bank
{
    public double Balance { get; private set; }
    public void Deposit(int amount)
    {
        Balance += amount;
        Console.WriteLine("Deposited: " + amount);
        Console.WriteLine("Updated Balance: " + Balance);
    }
    public void Deposit(double amount)
    {
        Balance += amount;
        Console.WriteLine("Deposited: " + amount);
        Console.WriteLine("Updated Balance: " + Balance);
    }
    static void Main()
    {
        Bank b = new Bank();
        b.Deposit(1000);
        b.Deposit(2500.75);
    }
}
Output: <img width="470" height="191" alt="image" src="https://github.com/user-attachments/assets/05e282dd-30aa-48a2-9c07-9562a29d197e" />

   

3. Create a class Student with properties like RollNo, Name, and Marks. Include methods to
accept details and display the result. Implement method overloading for accepting
student data with different parameter lists.

Code:
using System;
class Student
{
    public int RollNo;
    public string Name;
    public double Marks;
    public void AcceptDetails(int rollNo, string name)
    {
        RollNo = rollNo;
        Name = name;
    }
    public void AcceptDetails(int rollNo, string name, double marks)
    {
        RollNo = rollNo;
        Name = name;
        Marks = marks;
    }

    public void Display()
    {
        Console.WriteLine($"Roll No: {RollNo}, Name: {Name}, Marks: {Marks}");
    }
    static void Main()
    {
        Student s1 = new Student();
        s1.AcceptDetails(1, "Kashish",85);
        s1.Display();
        Student s2 = new Student();
        s2.AcceptDetails(2, "Dharmi", 89.5);
        s2.Display();
    }
}
Output:  <img width="667" height="120" alt="image" src="https://github.com/user-attachments/assets/d51209e0-81d4-4132-b475-89b6e9e92de9" />

 

4. Create a base class Employee and derived classes Manager and Developer. Override a
method CalculateBonus to calculate bonus differently for each employee type.

Code:
using System;
class Employee
{
    public virtual void CalculateBonus(double salary)
    {
        Console.WriteLine("Bonus: " + (salary * 0.05));
    }
}
class Manager : Employee
{
    public override void CalculateBonus(double salary)
    {
        Console.WriteLine("Manager Bonus: " + (salary * 0.10));
    }
}
class Developer : Employee
{
    public override void CalculateBonus(double salary)
    {
        Console.WriteLine("Developer Bonus: " + (salary * 0.08));
    }
}
class Program
{
    static void Main()
    {
        Manager m = new Manager();
        Developer d = new Developer();
        m.CalculateBonus(50000);
        d.CalculateBonus(40000);
    }
}

Output:  <img width="392" height="114" alt="image" src="https://github.com/user-attachments/assets/1bfc9bc5-28d4-43b7-98bf-efe7fd3d4b23" />

 

5. Create a base class Account and derived classes SavingsAccount and FixedDeposit.
Override a method CalculateInterest to compute interest differently for each account
type.

Code:
using System;
class Account
{
    public virtual void CalculateInterest(double amount)
    {
        Console.WriteLine("Interest: " + (amount * 0.05));
    }
}
class SavingsAccount : Account
{
    public override void CalculateInterest(double amount)
    {
        Console.WriteLine("Savings Account Interest: " + (amount * 0.04));
    }
}
class FixedDeposit : Account
{
    public override void CalculateInterest(double amount)
    {
        Console.WriteLine("Fixed Deposit Interest: " + (amount * 0.07));
    }
}
class Program
{
    static void Main()
    {
        SavingsAccount s = new SavingsAccount();
        FixedDeposit f = new FixedDeposit();
        s.CalculateInterest(10000);
        f.CalculateInterest(10000);
    }
}
Output:  <img width="520" height="130" alt="image" src="https://github.com/user-attachments/assets/5a39e595-ab5e-42b9-8beb-b05b8dc8cabd" />

 

6. Create a class Student with RollNo, Name, and Marks. Write a constructor to initialize
these values and a method Display to show them. Create at least two objects in Main
and display their details.

Code:
using System;
class Student
{
    int RollNo;
    string Name;
    double Marks;
    public Student(int rollNo, string name, double marks)
    {
        RollNo = rollNo;
        Name = name;
        Marks = marks;
    }
    public void Display()
    {
        Console.WriteLine($"Roll No: {RollNo}, Name: {Name}, Marks: {Marks}");
    }
    static void Main()
    {
        Student s1 = new Student(1, "Kashish", 90);
        Student s2 = new Student(2, "Dharmi", 85);
        s1.Display();
        s2.Display();
    }
}
Output:  <img width="628" height="119" alt="image" src="https://github.com/user-attachments/assets/3b4edd5d-af01-4091-97fe-ea8b5be3cc11" />

 

7. Create an abstract class Employee with an abstract method CalculateSalary. Create
Manager and Developer classes that override CalculateSalary and display their salaries.

Code:
using System;
abstract class Employee
{
    public abstract void CalculateSalary();
}

class Manager : Employee
{
    public override void CalculateSalary()
    {
        Console.WriteLine("Manager Salary: 80000");
    }
}

class Developer : Employee
{
    public override void CalculateSalary()
    {
        Console.WriteLine("Developer Salary: 60000");
    }
}
class Program
{
    static void Main()
    {
        Employee m = new Manager();
        Employee d = new Developer();

        m.CalculateSalary();
        d.CalculateSalary();
    }
}
Output:  <img width="463" height="119" alt="image" src="https://github.com/user-attachments/assets/5fe6cce3-6ea5-4447-ba5d-5373f554cc93" />

 

8. Create a base class Shape and derived classes Rectangle and Circle. Implement method
overriding to calculate the area of the respective shapes. Include constructor chaining
and use of abstract class.

Code:
using System;
abstract class Shape
{
    public abstract double CalculateArea();
}
class Rectangle : Shape
{
    double Length, Breadth;
    public Rectangle(double l, double b)
    {
        Length = l;
        Breadth = b;
    }

    public override double CalculateArea()
    {
        return Length * Breadth;
    }
}
class Circle : Shape
{
    double Radius;
    public Circle(double r)
    {
        Radius = r;
    }
    public override double CalculateArea()
    {
        return 3.14 * Radius * Radius;
    }
}
class Program
{
    static void Main()
    {
        Rectangle rect = new Rectangle(5, 3);
        Circle cir = new Circle(4);
        Console.WriteLine("Area of Rectangle: " + rect.CalculateArea());
        Console.WriteLine("Area of Circle: " + cir.CalculateArea());
    }
}
Output:  <img width="402" height="109" alt="image" src="https://github.com/user-attachments/assets/39448885-166c-4dd9-8918-7ec1726966b0" />

 


