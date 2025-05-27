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

The classifier module is composed of 4 methods:

- The main method, classifier(), orchestates all actions performed by the module while also doing most of the computation.

- The read_habitat() method reads documents previously stored by the formatter module and returns them to the main method.

- The engine_loader() reads from a yaml configuration file the rules that the module must follow, as explained in the previous section.

- The insert_habitat_curated() method stores the classified information under a new client called ANMdb_curated on a document with the name indicated on the function parameter

- The return value will be True in case everything is OK and False otherwise.

- As input parameters we have: c_name, used to indicate the name of the document to read from; c_out, that is the name of the document where the classified information will be stored and config_file, that holds the name of the configuration file containing the rules of the classification engine.

# Engine loader for habitat 

- This module also helps to classify living beings depending on the niche that they occupy in the habitat they live. For this purpose, two main niches have been defined, aquatic and terrestial. Having this in account, we can classify a species between this two by the data defined in a configuration yaml file under config_habitat directory.

- The engine loader loads the configuration file as a dictionary and uses it as the return value. For the loader to work, it needs the configuration file to follow this structure:

![image](https://github.com/user-attachments/assets/25dd4c51-7f76-44c3-b12a-86a7a316ba72)

Where Niche_A classifies a species as a terrestrial living being and Niche_B as an aquatic one. Multiple niches can be defined under each category.

# Classifier habitat design
![classifier_habitat_diagram](https://github.com/user-attachments/assets/fb4f13fa-3028-4e16-9a90-9b05d67ebbcc)

- This part of the module works in a similar way as the one shown above. The loaded habitat will transition from one collection to another where the terrestrial or aquatic tag (or both) will be added to each living organism of the collection.

- Now, the read_habitat_curated() reads from the ANMdb_curated client instead from the ANMdb_non_curated one.

- The return value will be True if everything is ok and False otherwhise
