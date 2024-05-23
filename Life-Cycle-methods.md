https://www.youtube.com/watch?v=0KWQLFI8mFE

**Life Cycle Methods:**

1. ngOnChanges
2. ngOnInit
3. ngDoCheck
4. ngAfterContentInit
5. ngAfterContentChecked
6. ngAfterViewInit
7. ngAfterVireChecked
8. ngOnDestroy

**ngOnChanges():** will be called only when a child component receives a value from parent component using @input decorator.

**ngDoCheck():**  does fire when the input property is an array/object like customer class etc and will be called every time a change detection system detects a change

![image](https://github.com/sravanthimendu98/angular/assets/170400802/0f8c4d4d-7415-4fc2-a716-0b6298ba6c2f)

**ngAfterContentInit**: This will be executed only once(single time) after the ngDoCheck.

**ngAfterContentChecked**: This will be executed after the ngDoCheck and ngAfterContentInit, and next time it will be executed after ngOnCheck as the ngAfterContentInit is executed only once at initial loading. and this can be used when contionuous execution after the ngOnCheck.





