https://angular.dev/guide/templates/pipes

A pipe must have two things:

A name, specified in the pipe decorator
A method named transform that performs the value transformation.

![image](https://github.com/user-attachments/assets/e5d307c2-3cd0-4df3-ba13-b94ef261d22b)

[Naming convention for custom pipes](https://angular.dev/guide/templates/pipes#naming-convention-for-custom-pipes)
The naming convention for custom pipes consists of two conventions:

* name - camelCase is recommended. Do not use hyphens.
* class name - PascalCase version of the name with Pipe appended to the end
