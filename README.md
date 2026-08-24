# Room Allotment and Booking System

A command-line room allotment and booking system built in **C++**, using **Object-Oriented Programming** and **Data Structure & Algorithm (DSA)** concepts with multiple parameters.

## Problem Statement

A software developer is someone with multiple horizons of skills and ideas — be it DevOps, debugging, or programming. Working as a software engineer at a software company, **IS Robotics**, the task is to build a mock **CLI (Command Line Interface)** application that implements a room allotment system.

A bare-bones system has to be built that is capable of:
- Booking a room
- Checking the current status of a room

The room spaces are designed to be **customizable** and can be configured according to the needs and purpose of the booking.

## Required Features

### Scheduling Capabilities
1. Book a room
2. Set the host
3. Set the start time
4. Set the end time
5. Set the chair booking capability
6. Define the room number

## Tech Stack

- **Language:** C++
- **Concepts:** Object-Oriented Programming, Data Structures & Algorithms
- **Data Handling:** Classes and multidimensional arrays for room booking, host assignment, time-slot scheduling, chair allocation, room availability tracking, and search operations

## Features Implemented

- Room booking and reservation management
- Host assignment for each booking
- Time-slot scheduling (start time / end time)
- Chair allocation per room booking
- Room availability tracking
- Search functionality across bookings

## How to Run

```bash
g++ -o room_allotment main.cpp
./room_allotment
```

*(Update the compile command above with your actual source file name(s) if different.)*

## Sample Usage

```
Welcome to the Room Allotment and Booking System!

1. Book a Room
2. Check Room Status
3. Search Bookings
4. Exit

Enter your choice: 1
Enter Room Number: 
Enter Host Name: 
Enter Start Time: 
Enter End Time: 
Number of Chairs Required: 
Room booked successfully!
```

## Future Enhancements

- Persistent storage (file/database) for bookings
- Conflict detection for overlapping time slots
- Multi-room comparison and recommendation
- GUI or web-based front end

## Author

Hoshika Reddy Konda
