## Overview
![The Clean Architecture](https://blog.cleancoder.com/uncle-bob/images/2012-08-13-the-clean-architecture/CleanArchitecture.jpg)

## Dependency Rule
A fairly sophisticated system will be made up of several modules. Modules closer to the I/O mechanisms are low level modules and those further are high level modules. For example, from the diagram above **Controllers** are a lower level module and **Use Cases** a higher level module. The dependency rule states that source code dependencies should always point inwards, this means lower level modules should depend on higher level modules. Enforcing this rule will insulate the higher level modules from changes in lower level modules.

This rule can be broken in a rather subtle way, when we have data formats declared in low level modules leaking into the higher level modules. We should remain cautious to make sure this doesn't happen. A possible solution is to declare a boundary between the high level and low level modules. Data crossing this boundary is represented in a format suitable for it's destination module.

## Entities
Entities are a presentation of **Critical Business Rules**. Critical business rules would exist even if there were no system to automate them. Critical business rules require **Critical Business Data** to work with. This is the data that would exist even if the system was not automated.

For example, in a bank system we have the business rule charge N% for a loan; it doesn't matter whether it's a computer or clerk that does the calculation. This is a Critical Business Rule.
To calculate the loan, we need the interest rate, loan balance and payment schedule this is critical business data. It would exist even if the system was **not automated**.

The critical business rules and critical business data are so tightly coupled that it would be absurd for them not to be a single object. This object is the **Entity**.

## Use Cases
Use cases are a type of business rules that make the business money by constraining how the automated system operates. For example, requiring that a user is authenticated before they make a loan application. Refer to this [use case](https://github.com/jobala/journaly/issues/2) to see the format of a use case.

When represented in code a use case is an object with functions that implement application specific business rules, it will also have data elements that include the input and output data and references to appropriate Entities with which it interacts.

## Interface Adapters
These are set of adapters that convert data from a format most convenient for the use case and entities to the format most convenient most convenient to some external agency such as the database or the web. 

## Framework & Drivers
Frameworks and drivers helps us develop faster and more often than not are 3rd party. We don't want to marry our systems to them, least they change the terms and conditions like what React did at some point. We want to make them a non-issue and that's why we place them in the outer most layer, where they can do little harm.