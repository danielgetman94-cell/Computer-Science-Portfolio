# Daniel Getman – Computer Science Portfolio

I am a Computer Science student at Southern New Hampshire University. This repository contains coursework and projects that show what I am learning as I work toward my degree.

## CS 250 – Software Development Lifecycle

CS 210 Project Reflection – Corner Grocer
Project Summary
The Corner Grocer project was a C++ program designed to help a grocery store track how often items were purchased. The program reads information from an input file and allows users to search for items, view purchase frequencies, and display a histogram of purchases.
What I Did Well
I did well with organizing the program into separate functions and making the menu easy to use. I also worked on making sure the program could read the input file and display the correct information.
Possible Improvements
I could improve the program by adding stronger input validation and better error handling if the input file cannot be opened. These improvements would make the program more reliable and easier to use.
Challenges and Solutions
One of the more challenging parts was working with file input and making sure the program counted items correctly. I worked through the code, tested the different menu options, and corrected problems as they came up.
Transferable Skills
This project helped me practice C++ programming, file handling, loops, functions, and working with maps to store information. These skills will be useful in future programming projects.
Maintainability and Readability
I used separate functions to organize the program and make the code easier to understand. Keeping the code organized makes it easier to find errors, update features, and maintain the program in the future.


---

## CS 230 – Operating Platforms

### The Gaming Room: "Draw It or Lose It"

**Briefly summarize The Gaming Room client and their software requirements. Who was the client? What type of software did they want you to design?**
The client, The Gaming Room, is a gaming company that originally developed an Android-only game called *Draw It or Lose It*. They wanted to expand their reach by transitioning the game into a distributed, web-based application that could support multiple platforms, including Windows, macOS, Linux, iOS, and Android. Their core requirements included supporting multiple simultaneous games, teams, and players, enforcing unique names across all entities, and ensuring reliable memory management, security, and cross-platform compatibility.

**What did you do particularly well in developing this documentation?**
I did a strong job of clearly breaking down the technical architecture and justifying my platform and design pattern recommendations. Specifically, I aligned the client's business goals with concrete technical choices, such as evaluating operating systems for cross-platform deployment and explaining how the Singleton and Iterator patterns directly solve the client's requirements for single-instance game management and unique entity validation.

**What about the process of working through a design document did you find helpful when developing the code?**
Working through the design document first acted as a blueprint that eliminated guesswork during implementation. By mapping out the class hierarchy (`Entity`, `Game`, `Team`, `Player`, and `GameService`) and deciding on the Singleton and Iterator patterns ahead of time, I was able to write cleaner, more modular Java code and avoid structural rewrites halfway through development.

**If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?**
If I were to revise one section, I would expand the security and scalability evaluation for the web-based deployment. While the document covers core functionality, Linux server architecture, and operating platform compatibility well, adding more specific load-testing benchmarks and a detailed database schema for persistent game states would make the design even stronger for a real-world production launch.

**How did you interpret the user's needs and implement them into your software design? Why is it so important to consider the user's needs when designing?**
I interpreted the client's needs by focusing on accessibility, reliability, and ease of use. Because the client wanted players on any device to join games seamlessly without naming conflicts or crashes, I prioritized a web-based client-server architecture and enforced strict uniqueness checks in the backend logic. Considering the user's needs early in the design phase is critical because even well-written code fails if it does not solve the actual problem, scale to the audience, or provide a smooth experience on the platforms users prefer.

**How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar software application?**
My approach started with thoroughly analyzing the client's constraints and functional requirements before jumping into any code. I broke the system down into core objects, identified shared attributes to use inheritance effectively, and matched recurring problems to proven software design patterns. In the future, I will continue using this top-down approach alongside UML diagrams, trade-off matrices for comparing platforms or frameworks, and iterative reviews to catch edge cases before development begins.


---

## CS 255 – System Analysis and Design

### DriverPass System

**Briefly summarize the DriverPass project. Who was the client? What type of system did they want you to design?**
The client for this project was DriverPass, a company looking to build a web-based driver education and road test scheduling system. They wanted a system that would allow students to register for accounts, sign up for driving lessons, schedule road tests, and track their progress, while giving instructors and administrators the tools to manage schedules, lesson availability, and student records in one place.

**What did you do particularly well?**
I did a strong job of translating the client's high-level goals into clear functional and non-functional requirements, and then mapping those requirements directly into structured UML diagrams. Breaking down the system into use cases, class diagrams, and sequence diagrams helped keep the overall architecture organized and easy to follow from the business requirements all the way through the system design.

**If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?**
If I were to revise one part of my work, I would refine the visual layout and level of detail in my UML class and sequence diagrams. Making the diagrams cleaner to read at standard zoom and adding more explicit edge-case handling, such as scheduling conflicts, cancellations, and error states, would make the system design document even more useful for a development team.

**How did you interpret the user's needs and implement them into your system design? Why is it so important to consider the user's needs when designing?**
I focused on the main roles using the system, including students, instructors, and administrators, and designed workflows that keep common tasks like booking lessons and checking schedules simple and reliable. Considering the user's needs early in the design phase is essential because a system is only successful if it actually solves the user's problems. Catching usability gaps and missing requirements on paper is also much cheaper and faster than fixing them after code has already been written.

**How do you approach designing software? What techniques or strategies would you use in the future to analyze and design a system?**
My approach is to start by gathering and organizing clear business requirements before making any technical decisions. From there, I break the system down into user roles, core workflows, and data models. In the future, I will continue using techniques like requirements traceability, use case modeling, UML class and sequence diagrams, and iterative feedback reviews to make sure every part of the design aligns with what the client actually needs.
