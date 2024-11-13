- This module is used to clasify species previously formatted by the formatter module. It uses yaml configuration files stored under a folder called config/. Over there, different engine configurations can be stored to have different criteria to choose used to classify living beings in different ways.

- The engine loader will check for formatting errors using the cerberus library and will continue with the classification if everything is ok. To properly work, configuration files must follow the following format:


![image](https://github.com/user-attachments/assets/2d3b7749-0659-4b84-b83e-8a0111f4d946)


- The configuration file can have as much categories as wanted. Tag and requirements fields are compulsory, under requirements we can define or/and rules composed of diet/kingdom key value fields. The engine will check the corresponding field in the document stored in the formatter's mongoDB client for each animal and will assign a category if the requirements are met, for example:

