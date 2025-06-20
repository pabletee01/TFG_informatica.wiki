# Installation process (Ubuntu)

To install all requirments you'll first need to install python and the virtual environment tools

```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv
```

To install all necessary requirements to run the application, a script has been provided. To run the script, go to the base directory of the project and run `./setup.sh`.

Once the script has been executed, you need to activate the newly created virtual environment. To do that, type on the terminal `source venv/bin/activate` and then run the app with `python3 main.py`.

Be sure to have an instance of MongoDB database listening on port 27017 before running the program. To install MongoDB on Ubuntu go to https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/ and follow the instalation process.