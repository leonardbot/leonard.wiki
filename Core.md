It's a short description of all modules in Leonard core.

Leonard core placed in '/leonard' folder and it's main engine of bot. It's thing that connecting adapters and plugins.

* **[adapter.py](https://github.com/leonardbot/leonard/blob/master/leonard/adapter.py)** - classes and functions for connecting bot with adapter.
* **[bot.py](https://github.com/leonardbot/leonard/blob/master/leonard/bot.py)** - main bot file. It connects all core modules and makes it work.
* **[config.py](https://github.com/leonardbot/leonard/blob/master/leonard/config.py)** - configs of plugins and adapters are in \_\_doc\_\_ so we need some tools for parsing it. 
* **[db.py](https://github.com/leonardbot/leonard/blob/master/leonard/db.py)** - class with functions for working with MongoDB database that used for storing users information
* **[exceptions.py](https://github.com/leonardbot/leonard/blob/master/leonard/exceptions.py)** - decorators, functions for handling exceptions in bot core and modules.
* 