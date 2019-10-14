In downloaded project, you can see two implementation classes and one test class.

Description:

1) **Incrementable.swift** - this class is interface for future implementation classes. I very like SOA architecture and i think almost all classes with logic have to be covered by protocols. This approach helps us to reuse our objects, expand themselves and write more useful unit-tests.

2) **Incrementor.swift** - This class inherited from **Incrementable** protocol and implements it. Also it contains two properties: currentNumber and maxValue. First variable is our number, which will be incremented, and second variable constraints maximum value of first variable. 

In this class we implements all protocol methods. 