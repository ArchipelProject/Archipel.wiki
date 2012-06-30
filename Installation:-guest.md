You can install all modules in your guest os to be able to run runarchipelguest script, but only archipel-core is needed for archipel-guest. so to have a clean install you can do:

`cd /path/to/ArchipelAgent/`

`cd archipel-core`

`python setup.py install`

`cd ../archpel-gurst`

`python setup.py install`