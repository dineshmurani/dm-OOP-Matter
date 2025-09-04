Matter
In the previous two exercises, we created a Water and Mercury class. You probably noticed that we used the same exact state method for both classes. However, repeated code is a bad practice and should be avoided. One way to avoid typing the state method more than once is to create a parent class from which both Water and Mercury inherit. That way you only have to write the state method in the parent class and Water and Mercury will have access to state since they will inherit the method from their parent. It makes sense to name the parent Matter since Water and Mercury are both matters.

Your exact task for this exercise is to create a Matter parent class, and a Water, and Mercury child class. Specifically, your tasks are:

1. Create a Matter class which has:

    1.1 An __init__ method with a self and temperature argument.

    1.2. A state method with a self argument. The method should behave exactly as it did in the previous exercises returning 'gas', 'liquid', or 'solid' depending on the value of temperature.

    1.3 A freezing_temperature and boiling_temperature class variable, both equal to None.

2. Create a Water and Mercury class which inherit from Matter and:

    2.1 Each class should have a freezing_temperature and boiling_temperature class variable equal to 0 and 100 for water, and -38.83 and 356.7 for mercury, respectively.