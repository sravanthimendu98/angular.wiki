****Unrelated Components: Sharing Data via a Service****

A shared service acts as a central point for data manipulation and communication between components. Components can share data by injecting and accessing the service.

In the service, we create a private BehaviorSubject that will hold the current value of the message. We define a currentMessage variable to handle this data stream as an observable that will be used by the components. After that, we create a function that calls next on the BehaviorSubject to change its value.

The parent, child, and sibling components all receive the same treatment. We inject the DataService in the constructor, then subscribe to the currentMessage observable and set its value equal to the message variable.

![image](https://github.com/sravanthimendu98/angular/assets/170400802/ca8c77ef-2e91-442f-bb1d-b4c66dcb9093)

![image](https://github.com/sravanthimendu98/angular/assets/170400802/39c2c3ac-c84d-4d96-a96a-5fb6b602c91b)

