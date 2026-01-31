1 **what is software? what is software engineering ?**

Ans= What is Software Engineering?



Software Engineering is a branch of engineering that deals with the systematic design, development, testing, deployment, and maintenance of software using engineering principles.



In simple words:



Software engineering is how we professionally build good, reliable, and efficient software.



2 **Explain types of software** 

Ans= two major types

&nbsp;    1️⃣ System Software



System software controls the working of computer hardware and provides a platform for application software.



Functions:



Starts the computer



Manages memory, files, and devices



Provides an interface between user and hardware

&nbsp; 2️⃣ Application Software



Application software is designed to perform specific tasks for users.



Types of Application Software:

a) General-Purpose Application Software



Used for common tasks.



Examples:



MS Word (word processing)



MS Excel (spreadsheets)



PowerPoint (presentations)



Web browsers (Chrome, Firefox)

3️⃣ Programming Software



Used to develop other software.



Examples:



Programming languages: C, Java, Python



IDEs: Visual Studio, Eclipse

&nbsp;

3 **what is SDLC ? Explain each phase of SDLC ?** 

**Ans =** Activities:

🔄 What is SDLC?



SDLC (Software Development Life Cycle) is a systematic process used to develop high-quality software in a planned, structured, and cost-effective way.



👉 It defines all the stages involved in software development, from idea to maintenance.1️⃣ Requirement Analysis



In this phase, the needs of the user/customer are identified.



Activities:



Collect user requirements



Understand system needs



Feasibility study (technical, economic, operational)



Output:

📄 Software Requirement Specification (SRS)



2️⃣ System Design



The overall architecture and design of the system is prepared.



Activities:



Design system structure



Decide hardware and software requirements



Database and interface design



Output:

📐 System Design Document (SDD)



3️⃣ Implementation (Coding)



The actual programming of the software is done in this phase.



Activities:



Write source code



Follow coding standards



Unit testing by developers



Output:

💻 Program code



4️⃣ Testing



The software is tested to find and fix errors.



Unit testing



Integration testing



System testing



User acceptance testing



Goal:

Ensure the software works correctly and as per requirements



5️⃣ Deployment



The software is released and installed for users.



Activities:



Install software at user site



Configure system



Provide user training



Output:

🚀 Working software in real environment



6️⃣ Maintenance



After deployment, software needs continuous support and updates.



Activities:



Bug fixing



Performance improvement



Adding new features



Security updates



This is the longest phase of SDLC.



🔁 SDLC Diagram (Text Form)

Requirement Analysis

&nbsp;       ↓

&nbsp;  System Design

&nbsp;       ↓

&nbsp;Implementation

&nbsp;       ↓

&nbsp;    Testing

&nbsp;       ↓

&nbsp;  Deployment

&nbsp;       

&nbsp;4 **what is DFD ? create a DFD diagram on Flipkart**



&nbsp;DFD (Data Flow Diagram) is a graphical representation of how data flows within a system.



It shows:



Input of data



Processing of data



Storage of data



Output of data



👉 DFD focuses on what data flows, not how processing is done.

el-0 DFD (Context Diagram – Flipkart)

&nbsp;       ┌───────────┐

&nbsp;       │  Customer │

&nbsp;       └─────┬─────┘

&nbsp;             │ Order / Payment Details

&nbsp;             ▼

&nbsp;      ┌──────────────────┐

&nbsp;      │    Flipkart       │

&nbsp;      │  Online System   │

&nbsp;      └─────┬─────┬──────┘

&nbsp;            │     │

&nbsp;  Order Status   Payment Confirmation

&nbsp;            │     │

&nbsp;            ▼     ▼

&nbsp;       ┌───────────┐

&nbsp;       │  Customer │

&nbsp;       └───────────┘

5 **what is flow chart ? create a flowchart to make addition of two numbers** 

 **What is a Flowchart?**



A flowchart is a diagrammatic representation of an algorithm or process.

It shows the step-by-step flow of control using standard symbols.



👉 Flowcharts help in understanding, planning, and debugging a program.

Flowchart (Text Diagram)

&nbsp;  ┌───────────┐

&nbsp;  │   START   │

&nbsp;  └─────┬─────┘

&nbsp;        │

&nbsp;        ▼

&nbsp;┌─────────────────┐

&nbsp;│ Input A, B      │

&nbsp;└─────┬───────────┘

&nbsp;      │

&nbsp;      ▼

&nbsp;┌─────────────────┐

&nbsp;│   SUM = A + B   │

&nbsp;└─────┬───────────┘

&nbsp;      │

&nbsp;      ▼

&nbsp;┌─────────────────┐

&nbsp;│ Output SUM      │

&nbsp;└─────┬───────────┘

&nbsp;      │

&nbsp;      ▼

&nbsp;  ┌───────────┐

&nbsp;  │    STOP   │

&nbsp;  └───────────┘



📝 Step-wise Explanation



Start the program



Input two numbers A and B



Process: Add A and B



Display the result (SUM)



Stop the program

6 **what is use case diagram ? create a use case on bill payment on Paytm.**

**What is a Use Case Diagram?**



**A Use Case Diagram is a UML diagram that shows:**



**Actors (users or external systems)**



**Use cases (actions/functions)**



**The interaction between actors and the system**



**👉 It explains what the system does, not how it is done internally.**



**🔑 Components of a Use Case Diagram**

**Component	Meaning**

**👤 Actor	User or external system**

**⭕ Use Case	Function performed by the system**

**▭ System Boundary	Defines system scope**

**───	Relationship (interaction)**

**💸 Use Case Diagram: Bill Payment in Paytm**

**👤 Actor:**



**User**



**⭕ Use Cases:**



**Login**



**Select Bill Type**



**Enter Bill Details**



**Make Payment**



**Receive Confirmation**



**🟢 Use Case Diagram (Text Representation)**

        **👤 User**

          **|**

          **|----------------------|**

          **|                      |**

       **(Login)             (Select Bill Type)**

          **|                      |**

          **|                  (Enter Bill Details)**

          **|                      |**

          **|---------------->(Make Payment)**

                                  **|**

                             **(Receive Confirmation)**



        **┌──────────────────────────────────┐**

        **│            PAYTM SYSTEM           │**

        **└──────────────────────────────────┘**



 



