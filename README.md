# 🛒 WareHouse — C++ E-Commerce Platform

A robust, console-based e-commerce platform built entirely in C++. This project serves as a practical implementation of advanced Data Structures and Algorithms (DSA) to simulate a real-world online shopping store, complete with customer management, order processing, and dynamic delivery routing.

## 🧠 Data Structures & Algorithms Under the Hood
This platform is optimized using the following concepts:
* **Hash Table:** Ensures fast customer lookup and authentication ($O(1)$ average time complexity).
* **AVL Tree:** A self-balancing Binary Search Tree used for efficient takeaway order management and retrieval.
* **Linked List:** Maintains a dynamic queue for processing delivery orders.
* **Dijkstra's Algorithm:** Calculates the absolute shortest delivery route between the main warehouse and destination cities.
* **Prim's Algorithm (MST):** Computes the minimum cost for the local area delivery network within specific cities.

## ✨ Key Features
* **Secure User Authentication:** Customer registration and login with password protection.
* **Live Inventory Management:** A catalog of 10 products (high-end cameras) with real-time stock tracking.
* **Dynamic Home Delivery:** City and sub-area selection across 10 major Indian cities with calculated delivery charges.
* **Warehouse Takeaway:** Unique order IDs generated for quick in-person pickups.
* **Loyalty Program:** Customers earn points on purchases and can redeem them for discounts on future orders.
* **Admin Dashboard:** Secure portal to view all orders, manage product stock, export revenue reports, and backup/restore file data.
* **Data Persistence:** File-based storage ensures customer data, stock, and order histories are saved across sessions.

## 🏙️ Delivery Network
Home delivery is currently routed to the following cities:
`New Delhi` | `Mumbai` | `Bengaluru` | `Chennai` | `Kolkata` | `Pune` | `Hyderabad` | `Ahmedabad` | `Jaipur` | `Lucknow`

## 🔧 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/shivendra007-ai/ecommerce.git](https://github.com/shivendra007-ai/ecommerce.git)
   cd ecommerce