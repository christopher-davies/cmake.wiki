# Welcome to the cmake wiki!

### Description
The cmake.py script imports a config-data file (currently only CSV) and from a base-config+site configs and builds an individual configuration. 

### Meanings
* **config-data** - The file containing the keys and individual site data such as hostnames and ip addressing.
* **base-config** - The file holding the global IOS based configuration file.
* **template1** - The file holding individual site configuration which is concatenated to the base-config
* **keys** - Lowercase words used to replace items in the generated config. The config has words enclosed in curly brackets {keys} which should match the headings in the config-data file.    

### Command Line Switches
* **-d** = Display the base config and generated configs to the display. 
* **-w** = Write the generated configs to the filesystem.
* **-h** = Show help 
* **-c filename.csv** = Import a customer data CSV different to the default. 
* **-b filename.txt** = Import a base config file different to the default. 
* **-s siteRef** = Select a single site to process site 1 is the first line of config data below the heading.

### Defaults
* Customer data filename: **config-data.csv**
* Base Configuration filename: **base-config.txt**
* Display generated configuration to the display: **NO**
* Write generated configuration to the filesystem: **NO**
* Generated configuration site filenames: **{hostname}.txt**