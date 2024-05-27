**@Input** and **@Output** : allow Angular to share data between the parent context and child directives or components. An @Input property is writable while an @Output property is observable.

### @Input and @Output are independent:

If the nested component is such that it only needs to send data to its parent, you need @Output but wouldn't need an @Input). and if the child only needs to receive data from the parent, you'd only need @Input.

![image](https://github.com/sravanthimendu98/angular/assets/170400802/0fd8bd85-71ee-4eae-89a4-09cc4e488964)
