# Limit Order Book Simulator



## Overview



This project implements a high-performance **price-time priority matching engine**, a core component of modern financial exchanges. It efficiently processes market and limit orders, ensuring fair and transparent trade execution based on established rules. This simulator is designed with a focus on low-latency operations and robust handling of various order types.



## Features



*   **Price-Time Priority Matching:** Orders are matched based on price (best price first) and then time (earliest order at that price first).
*   
*   **Market Orders:** Immediately executable orders that trade against the best available prices in the order book.
*   
*   **Limit Orders:** Orders to buy or sell at a specified price or better, remaining in the order book until filled or cancelled.
*   
*   **Order Management:** Supports adding, cancelling, and modifying orders within the book.
*   
*   **Trade Generation:** Automatically generates trades when buy and sell orders cross.
*   


## Technical Details



*   **Language:** C++
*   
*   **Data Structures:** Utilizes `std::map` for efficient price-level management and `std::list` (or similar custom linked list) for time-priority within price levels, enabling O(1) insertion/deletion of orders within a price level.
*   
*   **Design:** Object-oriented design emphasizing modularity and clear separation of concerns for order book components, order types, and matching logic.
*   
*   **Testing:** Includes unit tests to validate matching logic, order handling, and edge cases.
*   


## Why C++?



C++ was chosen for its performance characteristics, which are critical in financial systems where every microsecond counts. The ability to manage memory directly and optimize data structures allows for the creation of a highly efficient matching engine capable of handling significant order flow.



## Getting Started



To build and run the simulator:



```bash

git clone https://github.com/josephmcode/limit-order-book-simulator.git

cd limit-order-book-simulator

mkdir build

cd build

cmake ..

make

./limit_order_book_simulator

```



## Future Enhancements



*   Integration with a market data feed.
*   
*   Support for more complex order types (e.g., Iceberg, Stop-Loss).
*   
*   Performance benchmarking and optimization with tools like Google Benchmark.
*   
*   Persistence of order book state.
*   













