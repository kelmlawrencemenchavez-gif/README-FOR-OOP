# README-FOR-OOP
THE DAILY GRIND STALL
OBJECT-ORIENTED PROGRAMMING PROJECT DOCUMENTATION
THE DAILY GRIND STALL
Food Ordering System

Project Members
1. KELM LAWRENCE ALEGRADO
2. JANA FLORES
Course / Subject: IT – OOPROG21|23853

Schedule: M.W.F. (7:30 AM – 10:30 AM)

1. Project Overview
The Daily Grind Stall is a simple Java-based food ordering system designed to simulate the ordering process of a small coffee and pastry shop.

The system allows customers to view the available menu, select food and drinks, enter their desired quantities, and receive a receipt showing their orders, subtotal, discount, and final payment amount.

The system offers two main menu options:
1. View Menu – Displays all available drinks and pastries, including their item codes, names, prices, categories, and remaining stocks.
2. Place an Order – Allows customers to select items using their item codes and specify their desired quantities.
The system also includes a discount feature. Customers who reach a subtotal of PHP 200 or more receive a 10% discount.
Main objectives
- To create a simple and functional food ordering system using Java.
- To demonstrate the application of Object-Oriented Programming (OOP) concepts.
- To organize the program using separate classes and an interface.
- To manage menu items, quantities, prices, and available stocks.
- To automatically calculate discounts and generate receipts.

2. Explanation of Each Class
The project consists of six Java components:

1. OrderingApp

Main class / System controller



Purpose:

The OrderingApp class is the main class of the system. It controls the overall ordering process and connects the different classes.

Important methods:
Method	Purpose
main()	Starts the program.
readInt()	Accepts and validates numerical input.
viewMenu()	Displays all available menu items.
findItem()	Searches for an item using its code.
placeOrder()	Handles customer orders and stock updates.
printReceipt()	Calculates discounts and displays the receipt.

Example:

When the customer chooses option 2, placeOrder() is called. It allows the customer to select Milk Tea, Spanish Latte, or any available pastry.



2. MenuItem

Abstract parent class


Purpose:

The MenuItem class serves as the parent class of Drink and Pastry. It contains the common information and behaviors shared by all menu items.

Private attributes:
- code – Unique identification code of an item.
- name – Name of the food or drink.
- category – Category of the item.
- price – Price of the item.
- stock – Available quantity.
Important methods:
- getCode() – Returns the item code.
- getName() – Returns the item name.
- getCategory() – Returns its category.
- getPrice() – Returns its price.
- getStock() – Returns available stock.
- reduceStock() – Decreases the available stock.
- displayInfo() – Displays the item's information.
- computePrice() – Abstract method for calculating the total price.
Example:

Both Milk Tea and Cinnamon Roll have names, prices, and stocks. Instead of creating these attributes separately in each class, they are placed in the MenuItem parent class.



3. Drink

Child class of MenuItem


Purpose:

The Drink class represents all beverage products available in the shop.

It inherits the common attributes and methods from MenuItem.

Important methods:
- Drink() – Constructor that initializes a drink.
- computePrice() – Calculates the total price based on quantity.
- displayInfo() – Displays drink information with the [D] label.
Example:

new Drink("D01", "Milk Tea", 110.00, 15)

This creates a Milk Tea with an item code of D01, a price of PHP 110, and 15 available stocks.



4. Pastry

Child class of MenuItem


Purpose:

The Pastry class represents the food products available in the shop, such as Cinnamon Rolls, Blueberry Muffins, Croissants, and Cookies.

Important methods:
- Pastry() – Constructor that initializes a pastry.
- computePrice() – Calculates the total price based on quantity.
- displayInfo() – Displays pastry information with the [P] label.
Example:

new Pastry("P01", "Cinnamon Roll", 85.00, 10)

This creates a Cinnamon Roll with an item code of P01, a price of PHP 85, and 10 available stocks.



5. Discountable

Interface


Purpose:

The Discountable interface defines a method that must be implemented by a class that wants to provide discount functionality.

Method:

double applyDiscount(double amt);

This method accepts an amount and returns the calculated discount.

Example:

The system uses this interface to determine how much discount should be deducted from the customer's subtotal.



6. BulkDiscount

Interface implementation class


Purpose:

The BulkDiscount class implements the Discountable interface. It contains the actual calculation for the shop's discount system.

Condition:
- If the subtotal is PHP 200 or higher, the customer receives a 10% discount.
- If the subtotal is below PHP 200, no discount is applied.
Example:

If the subtotal is PHP 300:

PHP 300 × 10% = PHP 30 discount.

Final total = PHP 270.



3. OOP Concepts Used in the Project
The Daily Grind Stall demonstrates five important Object-Oriented Programming concepts.
A. Encapsulation
Definition:

Encapsulation is the process of protecting the data inside a class by making its variables private and providing controlled access through methods.

Where is it used?

In the MenuItem class:
private String code;
private String name;
private String category;
private double price;
private int stock;


These attributes are declared private, which means other classes cannot directly access or modify them.

Instead, the program uses getter methods:
public String getName() {
    return name;
}

public double getPrice() {
    return price;
}

public int getStock() {
    return stock;
}


How it works in the system:

When OrderingApp needs to know the price of Milk Tea, it uses:
menu[index].getPrice();


It cannot directly access the private price variable.

Purpose: Encapsulation protects the information of each menu item and provides controlled access to its data.
B. Inheritance
Definition:

Inheritance allows one class to acquire the attributes and methods of another class.

Where is it used?

The Drink and Pastry classes inherit from the MenuItem class.
public class Drink extends MenuItem


public class Pastry extends MenuItem


The keyword extends indicates inheritance.

How it works in the system:

Both child classes automatically inherit common methods such as:
- getName()
- getPrice()
- getStock()
- getCode()
- reduceStock()
This means there is no need to rewrite these methods inside both Drink and Pastry.

Purpose: Inheritance reduces repeated code and makes the program more organized.
C. Abstraction
Definition:

Abstraction means hiding unnecessary implementation details and showing only the important features of an object.

Where is it used?

In the MenuItem class:
public abstract class MenuItem


It also contains an abstract method:
public abstract double computePrice(int qty);


How it works in the system:

The MenuItem class defines that every menu item must have a computePrice() method.

However, it does not provide the actual calculation.

The Drink and Pastry classes provide their own implementations.

For example:
@Override
public double computePrice(int qty) {
    return getPrice() * qty;
}


Purpose: Abstraction allows the program to define common requirements without specifying every implementation inside the parent class.
D. Polymorphism
Definition:

Polymorphism means one reference or method can represent different forms of objects.

Where is it used?

First, in the menu array:
MenuItem[] menu = {
    new Drink("D01", "Milk Tea", 110.00, 15),
    new Pastry("P01", "Cinnamon Roll", 85.00, 10)
};


Although the array type is MenuItem, it can store both Drink and Pastry objects.

Another example is:
item.displayInfo();


The program calls the correct overridden displayInfo() method depending on the actual object.
- If the object is a Drink, it displays [D].
- If the object is a Pastry, it displays [P].
The same applies to computePrice().

Purpose: Polymorphism allows different menu item types to use the same method name while performing their respective implementations.
E. Interface
Definition:

An interface is a structure that defines methods that implementing classes are required to provide.

Where is it used?

The project has an interface called Discountable.
public interface Discountable {
    double applyDiscount(double amt);
}


The BulkDiscount class implements it:
public class BulkDiscount implements Discountable


It provides the actual method implementation:
@Override
public double applyDiscount(double amt) {
    if (amt >= 200) {
        return amt * 0.10;
    }
    return 0;
}


How it works in the system:

The receipt method creates a discount object through the interface:
Discountable discount = new BulkDiscount();


Then it calculates the discount:
double discountAmt = discount.applyDiscount(subtotal);


Purpose: The interface establishes a common rule for discount calculations and separates the discount requirement from its implementation.
OOP Concepts Summary
OOP Concept	Class Used	Main Purpose
Encapsulation	MenuItem	Protects private attributes.
Inheritance	Drink, Pastry	Reuses parent class properties and methods.
Abstraction	MenuItem	Hides implementation details.
Polymorphism	MenuItem, Drink, Pastry	Allows overridden methods to behave differently.
Interface	Discountable	Defines the discount method requirement.


4. How the System Works
The system follows a simple ordering process, starting from the main menu until the receipt is generated.
Step-by-step system flow
1. Program Initialization
   
   The OrderingApp class starts the program and creates the available menu items, including drinks and pastries.
2. Display Welcome Message
   
   The system displays the shop name, welcome message, and available options.
3. Customer Selects an Option
   
   The customer can choose:
   - Option 1 – View Menu
   - Option 2 – Place an Order
   - Option 0 – Exit
4. View Menu
   
   The system displays all available items, their prices, item codes, categories, and stocks.
5. Place an Order
   
   The customer enters an item code, such as D01 for Milk Tea or P01 for Cinnamon Roll.
6. Enter Quantity
   
   The customer enters the desired quantity. The system checks whether the quantity is valid and whether enough stock is available.
7. Update Stock and Calculate Subtotal
   
   If the order is valid, the system reduces the available stock and calculates the subtotal using computePrice().
8. Apply Discount
   
   The BulkDiscount class checks whether the subtotal reaches PHP 200. If it does, a 10% discount is applied.
9. Generate Receipt
   
   The system displays the ordered items, quantities, prices, subtotal, discount, and final total.
10. Return to Main Menu or Exit
    
    The customer can continue using the system or select option 0 to exit.
Example of an actual transaction
Suppose a customer orders the following:
Item	Quantity	Price	Amount
Milk Tea	1	₱110	₱110
Spanish Latte	1	₱120	₱120
Cinnamon Roll	1	₱85	₱85
Subtotal			₱315
10% Discount			₱31.50
Final Total			₱283.50

The customer receives a 10% discount because the subtotal is above PHP 200.
