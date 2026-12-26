<div align="center">

# Restaurant Management System using Java

![Java](https://img.shields.io/badge/Java-1b2230?style=flat-square&logo=openjdk&logoColor=ff7a45)
![Console app](https://img.shields.io/badge/App-Console-1b2230?style=flat-square&labelColor=d9541e)

[Screenshots](#screenshots) · [Data structures](#data-structures-used) · [Modules](#modules) · [How to run](#how-to-run)

</div>

## Screenshots

| Main menu | Food menu | Order placement |
|:---:|:---:|:---:|
| <img src="images/mainmenu.png" alt="Main menu"> | <img src="images/foodmenu.png" alt="Food menu"> | <img src="images/orderplacement.png" alt="Order placement"> |

## Data Structures Used

| Component       | DSA Used      | Big-O       |
|----------------|---------------|-------------|
| Menu Search    | TreeMap       | O(log n)    |
| Order Queue    | LinkedList    | O(1) insert |
| Payments       | Stack         | O(1) push/pop |

## Modules

| File | Handles |
|:--|:--|
| `Main.java` | Entry point |
| `MenuManagement.java` | Menu items |
| `OrderManagement.java` | Orders |
| `PaymentManagement.java` | Payments |
| `CustomerManagement.java` | Customers |
| `InventoryManagement.java` | Inventory |

## How to Run

```bash
javac *.java
java Main
```
