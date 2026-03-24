# How is the software designed? Is the architecture appropriate? Do the
project follow any software design principle taught in the class?


The software is designed using a multi-tier architecture consisting of a frontend, backend, and database layer. The frontend (mobile app) is responsible for handling user interactions such as viewing available parking spots, performing manual check-ins, and receiving notifications. The backend is implemented using a server (Node.js) that processes requests, handles business logic, and communicates with the database. The database stores user data, parking spot availability, and transaction details.

This architecture is appropriate because it separates responsibilities across different layers. The frontend focuses on the user interface, while the backend manages the application logic and data processing. This separation improves scalability, maintainability, and allows independent development of each component. For example, updates to the mobile interface do not require changes to the backend logic, and vice versa.

The project follows several software design principles taught in class. First, it demonstrates separation of concerns by dividing the system into distinct layers (UI, logic, and data). Second, it follows modularity, as different features such as check-in, notifications, and parking management are implemented as separate components. Additionally, the use of design patterns such as the Strategy pattern for handling different check-in methods improves flexibility and extensibility. This allows new check-in methods to be added in the future without modifying existing code significantly.
