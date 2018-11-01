Welcome to the effectivejavasummary wiki!

# Consider factory methods instead of constructors

Advantages

1. Unlike constructors factory methods have names
2. They are not required to create new object each time they are invoked
3. Factory methods can return any subtype of the object instead of the object of the type itself
4. Classes of the returned object can vary from call to call as a function of input parameters
5. Returned object type need not exist at the time of implementation (use reflection to return)

Disadvantages
1. Subclassing (classes without public or protected constructors cannot be subclassed)
2. Discovery of factory methods (clear documentation is required)

# Consider builder when constructor has many parameters
# Enforce the singleton property with private constructor or an enum type