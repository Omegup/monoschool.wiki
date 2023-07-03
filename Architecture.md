![graph](https://svgshare.com/i/uu0.svg)

1. **Core:** This layer contains your domain models (DTOs, Entities). It represents the business rules and data structures that your application is dealing with.

2. **Ports:** This layer contains interfaces that your core layer uses to interact with outer layers. This ensures that your core layer is decoupled from specific technologies or third-party libraries used in outer layers.

3. **Services:** This layer contains the use cases of your application. They implement the business rules and coordinate the flow of data to and from entities and gateways.

4. **Adapters:** This layer contains the implementation of the interfaces defined in the Ports layer. Adapters translate data from the format most convenient for entities and use cases to the format needed by external agencies such as databases, web servers, etc.

5. **External:** This layer contains components responsible for presenting the data to the user and handling user inputs.

6. **App:** This layer ties everything together. It is responsible for creating and wiring together all the objects needed by your application.

