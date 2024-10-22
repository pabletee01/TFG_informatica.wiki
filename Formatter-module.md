= Formatter Module =

* This module is used to retrieve data from CSV files and store all the necessary information in a MongoDB instance.

* To work properly, the CSV files need to have 10 columns following this pattern:
  > scientific_name, domain, phylum, class, order, habitat, body_mass, absolute_size, nutrition_type

* Here's a diagram of how the module is structured:
  
![Diagrama_formatter](https://github.com/user-attachments/assets/8cb1bf36-37a7-4b59-adc5-fc642d863422)


* Two arguments are passed to the module: ''file'' and ''c_name''.
  - ''file'': Name of the CSV file under ''data/habitats''
  - ''c_name'': Name of the document to be stored in the MongoDB instance.

* The return value will be ''False'' in case something goes wrong or ''True'' otherwise.



