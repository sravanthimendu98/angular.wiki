https://www.javatpoint.com/angular-decorators

* **Class decorators**, such as @Component and @NgModule
* **Property decorators** for properties inside classes, such as @Input and @Output
* **Method decorators** for methods inside classes, such as @HostListener
* **Parameter decorators** for parameters inside class constructors, such as @Inject

**@Input** and **@Output** : allow Angular to share data between the parent context and child directives or components. An @Input property is writable while an @Output property is observable.

### @Input and @Output are independent:

If the nested component is such that it only needs to send data to its parent, you need @Output but wouldn't need an @Input). and if the child only needs to receive data from the parent, you'd only need @Input.

![image](https://github.com/sravanthimendu98/angular/assets/170400802/ae256c6f-9912-4200-aed4-e6858e695684)

![image](https://github.com/sravanthimendu98/angular/assets/170400802/0fd8bd85-71ee-4eae-89a4-09cc4e488964)

How to use @Output():

Use the @Output)() decorator in the child component or directive to allow data to flow from the child out to the parent.

![image](https://github.com/sravanthimendu98/angular/assets/170400802/7ee94cb8-3bbb-4fff-9b6e-dc2666c29368)

![image](https://github.com/sravanthimendu98/angular/assets/170400802/38eef4a0-b792-4efa-ba8f-8f76735e413e)


