# C++ and Python Integration with Apache Arrow (No PyArrow Dependency)

This project demonstrates how to build a C++ library that interacts with Apache Arrow arrays and schemas using only the Arrow C++ library (`libarrow`), without requiring the Python `pyarrow` package. It also shows how to create a Python extension that communicates with this C++ library, enabling efficient data exchange between C++ and Python.

## Key Features

- **No PyArrow Dependency:** The Python extension works directly with Arrow C++ objects, avoiding the need for `pyarrow` at build or runtime.
- **ABI-Stable Interoperability:** Utilizes Apache Arrow's stable C interface and Python's PyCapsule mechanism to safely share Arrow data structures between C++ and Python, even if they are built against different Arrow versions.
- **Efficient Data Sharing:** Enables zero-copy sharing of Arrow arrays and schemas between C++ and Python, minimizing overhead and maximizing performance.
- **Practical Example:** Provides a minimal, easy-to-understand example for integrating C++ and Python with Arrow, suitable for use as a template in your own projects.

## Use Cases

- Building high-performance Python extensions that process Arrow data in C++.
- Integrating C++ libraries with Python applications using Arrow as a common data format.
- Avoiding ABI compatibility issues when working with different Arrow versions.
