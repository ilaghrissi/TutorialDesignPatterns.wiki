# Design patterns
**1. Singleton pattern**
<p>
- change visibility of constructor to private in order to prevent the creation of multiple instances.<br/>
- Declare a static instance in the class.<br/>
- Create static method that will return the instance.<br/>
</p> 

**2. Factory method pattern**
<p>
- Create an interface that will be implemented by differents classes.<br/>
- Create differents classes to implement the interface.<br/>
- Create factory classe to get instance by passing the instance type.<br/>
</p> 

**3. Decorator pattern**
<p>
This pattern allows you to add new functionality to an existing object without changing its structure.<br/>
- Create an interface that will be implemented by differents classes.<br/>
- Create differents classes to implement the interface.<br/>
- Create abstract class implement the interface in order to override methods .<br/>
- Create decorator class to extends this abstract class which wraps the original class and provides additional functionality keeping class methods signature intact.<br/>
</p> 