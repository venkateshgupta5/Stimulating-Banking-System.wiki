Welcome to the Stimulating-Banking-System wiki!

# Inheritance 

**Inheriting the attributes and methods of a base class into a**
**derived class is called Inheritance.**
 _Syntax:_
 `class BaseClass:`
 `# Body of BaseClass`
 `class DerivedClass(BaseClass):`
 `# Body of DerivedClass`
 `Example:`
 `class Shape:`
 `unitOfMeasurement = 'centimetre'`
 `class Square(Shape):`
 `def __init__(self):`
 `# The attribute unitOfMeasurement has been`
`inherited from the class Shape to this class Square`
 `print("Unit of measurement for this square: ",`
`self.unitOfMeasurement)`
