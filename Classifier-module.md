# Engine loader module.

- This module is used to clasify species previously formatted by the formatter module. It uses yaml configuration files stored under a folder called config/. Over there, different engine configurations can be stored to have different criteria to choose used to classify living beings in different ways.

- The engine loader will check for formatting errors using the cerberus library and will continue with the classification if everything is ok. To properly work, configuration files must follow the following format:


![image](https://github.com/user-attachments/assets/2d3b7749-0659-4b84-b83e-8a0111f4d946)


- The configuration file can have as much categories as wanted. Tag and requirements fields are compulsory, under requirements we can define or/and rules composed of diet/kingdom key value fields. The engine will check the corresponding field in the document stored in the formatter's mongoDB client for each animal and will assign a category if the requirements are met, for example:

If we have a category like this:

![image](https://github.com/user-attachments/assets/97dc559a-4643-4fce-a1e2-a432ff7cb068)

And a living being formatted like this:

> {'_id': ObjectId('6734ede1628250c466fce33c'), 'name': 'Ulva_flexuosa', 'kingdom': 'Plantae', 'weight': 0.0, 'size': 0.0, 'diet': 'photoautotroph'}

It will meet the criteria needed to be CATEGORY_1 and will be stored in the curated data base client like this:

> {'_id': ObjectId('6734ede1628250c466fce33c'), 'name': 'Ulva_flexuosa', 'kingdom': 'Plantae', 'weight': 0.0, 'size': 0.0, 'diet': 'photoautotroph', 'class': {'CATEGORY_1'}}

Otherwise, if we have an animal like this:

> {'_id': ObjectId('6734ede1628250c466fce33a'), 'name': 'Tayassu_tajacu', 'kingdom': 'Animalia', 'weight': 22000.0, 'size': 88.934, 'diet': 'herbivore|omnivore'}

It will not be considered as CATEGORY_1 and will be stored like this:

> {'_id': ObjectId('6734ede1628250c466fce33a'), 'name': 'Tayassu_tajacu', 'kingdom': 'Animalia', 'weight': 22000.0, 'size': 88.934, 'diet': 'herbivore|omnivore', 'class': {}}

# Classifier design.
![Diagrama_Classifier](https://github.com/user-attachments/assets/7930ff4e-fee8-4b04-bd6a-663f501d18f6)

