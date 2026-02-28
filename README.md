# Order Management

A simple order management domain model built in Java, focused on object-oriented design and clean domain structure.

---

## Overview

This project models a basic order system containing:

- Client
- Order
- OrderItem
- Product
- OrderStatus (enum)

The application simulates order creation, item association, subtotal calculation, and total price aggregation.

---

## Concepts Applied

- Object-Oriented Programming (OOP)
- Composition relationships
- Enum types
- Encapsulation
- Domain modeling
- Date handling
- Collection manipulation
- Clean separation of responsibilities

---

## Domain Structure

Order  
 ├── Client  
 ├── OrderStatus  
 └── List<OrderItem>  
        └── Product  

---

## Features

- Order creation with timestamp
- Order status handling via enum
- Item subtotal calculation
- Order total calculation
- Structured `toString()` output formatting

---

## Technologies

- Java
- Git

---

## Purpose

This project was developed to strengthen backend fundamentals and domain-driven thinking using pure Java.
