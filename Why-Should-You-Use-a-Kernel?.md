- To reduce application development cost.

- Fast prototyping allows quick and speedy applications development and validation so that the application time to market is earlier; this can only become possible if the basic and critical parts of the application have already been made and thoroughly validated.

- The fact of dividing an application into independent tasks (or threads) structures the application to reduce its maintenance costs, but also cuts down the time taken to test and validate it.

- Code modularization forced by a kernel provides a methodology that brings under control the software development life cycle.
- For a given application field, software often have common parts that once integrated with a kernel, future applications can be accomplished at lower cost because the common functionalities have undergone intensive tests and validations. I/O functions of a microcontroller are examples of such a software reuse.

- A difficulty often found in practice is the temporal interdependencies between several tasks. These dependencies are generally scattered throughout the whole application and hidden in the tasks, making them difficult to reorder. However, if the designer only specifies the time constraints and lets the kernel manage these timing dependencies; modifying the constraints becomes an easy matter.