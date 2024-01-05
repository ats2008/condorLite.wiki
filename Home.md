# condorLite
A lightweight setup to scale your analysis using Condor.

Documentation is aligned towards analysis targeting [Opendata](http://opendata.cern.ch/) releases from CERN.

* current setup assumes a cluster like environment with a common filesysem mount for the condor worker nodes.

## Setup the working environmens

#### Setting up Python Environment
 * Launching a jupyter lab instance in a server 
 ```
 userXX@server $ apptainer exec docker://gitlab-registry.cern.ch/cms-cloud/python-vnc:python3.10.5 jupyter-lab --port=8889  --no-browser
 ```
 *  port forwarding the notebook to local browser.
 ```
 user@local $ sh -fN -L 8080:localhost:8889 userXX@server  
 ```
 * launch http://localhost:8080/ in local browser to access the jupyter notebook