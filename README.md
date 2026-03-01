Animal Rescue Dashboard

This project implements an interactive data dashboard for Grazioso Salvare using Python, MongoDB, and Dash. The application allows users to query, filter, and visualize animal rescue data through a web-based interface.
The system demonstrates database integration, modular CRUD design, and interactive data visualization to support decision-making workflows.

-Project Overview-
The dashboard connects to a MongoDB database containing animal rescue records. Users can filter data based on rescue categories and view the results in both tabular and graphical formats.
Key functionality includes:
  Database connection and authentication
  Reusable Create, Read, Update, Delete (CRUD) operations
  Dynamic filtering for rescue types
  Interactive data table
  Geographic visualization using map coordinates
  Data charts that update based on user selection

The application architecture separates database access logic from the user interface to improve maintainability and reuse.

-Technologies Used-
Language: Python
Database: MongoDB
Libraries:
Dash
Plotly
Pandas
PyMongo
Environment: Jupyter / local Python environment

-Design Reflection-
(Writing Maintainable, Readable, and Adaptable Programs)

To create maintainable and adaptable code, I focused on separating responsibilities between the user interface and database logic. The CRUD Python module developed in Project One was reused in Project Two to handle all database interactions. This modular approach allowed the dashboard to call simple methods without embedding database queries directly into the interface code. The advantage of this design is improved readability and flexibility. If the database structure changes or additional functionality is needed, modifications can be made within the CRUD module without rewriting the dashboard logic. This approach also supports reuse in future projects that require MongoDB access, allowing the same module to serve as a general-purpose data access layer.

-Approaching Problems as a Computer Scientist-

This project required working from client-style requirements provided by Grazioso Salvare. Instead of focusing only on technical implementation, I approached the problem by identifying the user’s goals, such as filtering rescue candidates and visualizing geographic distribution. Compared to earlier coursework, this project emphasized integration between multiple system components, including the database, data processing, and visualization layers. I used an incremental development strategy by first verifying database connectivity, then implementing filtering, followed by interactive components and visual outputs. In future projects, I would continue using a requirements-driven approach, validating data structures early, building modular components, and testing functionality in small increments to ensure the system meets client needs.

-What Computer Scientists Do and Why It Matters-

Computer scientists design systems that transform raw data into meaningful information that supports decision-making. In this project, the dashboard enables an organization to quickly identify suitable rescue animals based on specific criteria and visualize location patterns that could affect operational planning. For a company like Grazioso Salvare, tools like this improve efficiency by reducing manual data analysis and providing real-time insights. This type of work demonstrates how software development and data systems directly support organizational effectiveness. Projects like this also strengthen skills in database design, data integration, and interactive visualization, which are directly applicable to professional roles in software development, data engineering, and cybersecurity environments where structured data and system reliability are critical.

-Summary-

This project demonstrates my ability to design and implement a data-driven application that integrates database operations, modular architecture, and interactive visualization. The system emphasizes separation of concerns through a reusable CRUD data access layer, supporting maintainability, scalability, and adaptability to changing requirements.From a professional perspective, this work reflects core competencies in secure data handling, system organization, and reliable data workflows. Building applications that efficiently retrieve, filter, and present structured information is directly applicable to environments where data integrity, controlled access, and operational insight are critical, including cybersecurity and enterprise system development.
