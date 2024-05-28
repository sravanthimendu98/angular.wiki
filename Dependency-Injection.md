**Dependency Injection (DI)**

It is a  design pattern used to improve code modularity and testing by allowing a class to receive its dependencies from external sources rather than creating them itself. This is achieved through the Angular Injector, which is responsible for creating and managing the dependencies.

![image](https://github.com/sravanthimendu98/angular/assets/170400802/62c80d07-5a90-4f19-8bf1-4f9e06c4bb3e)

By using @Injectable({ providedIn: 'root' }), it ensures that the DataService is available as a singleton service throughout the entire application without needing to add it explicitly to any module's providers array. This approach makes the service tree-shakable and simplifies the dependency injection setup.
