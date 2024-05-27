****Unrelated Components: Sharing Data via a Service****

A shared service acts as a central point for data manipulation and communication between components. Components can share data by injecting and accessing the service.

In the service, we create a list object , and we are returning in getToDo function and we can accessing this service file in any of the component by adding in constructor
**constructor(public commonData: CommonService) { }**

The parent, child, and sibling components all receive the same treatment. We inject the DataService in the constructor, then subscribe to the currentMessage observable and set its value equal to the message variable.

![image](https://github.com/sravanthimendu98/angular/assets/170400802/ca8c77ef-2e91-442f-bb1d-b4c66dcb9093)

![image](https://github.com/sravanthimendu98/angular/assets/170400802/39c2c3ac-c84d-4d96-a96a-5fb6b602c91b)

