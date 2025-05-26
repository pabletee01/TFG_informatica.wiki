# Matrix Maker Design.

Diagram:

![Diagram 2025-05-26 12-48-57](https://github.com/user-attachments/assets/6af28d8a-b896-4334-9330-46b9b06da74d)

- The matrix maker module is composed of 1 method. Its main function is to convert the relations defined in the configuration file to a python dictionary that will be the output of the method. To do that, in addition to the structure defined in the classifier page, you can define lists of relations with other categories following this structure:

![image](https://github.com/user-attachments/assets/a8a0fe14-f57b-486a-9838-1177ec6da024)

- Where each category in the list of relations defines what kind of predation type is established between the two categories:

-- CATEGORY_M: 1 - defines a relation of consumer -> productor type, ANM will not be calculated between them, instead the connectivity factor will be the one that determines if a relation exists or not.

-- CATEGORY_Y: 2 - defines a relation in which ANM will be used to infere a posible relation between the categories

-- CATEGORY_Z: 3 - defines a parasitic relation in which inverse ANM will be used to determine if a relation exists or not.

