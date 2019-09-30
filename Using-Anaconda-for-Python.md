Your local PC may have Anaconda installed on it and may not have `pip` as the default package manager for Python.

In this case, please follow the steps below using **Anaconda Prompt**: 

***

Create a new Anaconda virtual environment (note that this is different from Python's own `virtualenv`.
```
conda create --name fhmp
```

***

Activate the new environment.
```
activate fhmp
```

***

Install `pip`.
```
conda install pip
```

***

Install dependencies using `pip`.
```
pip install -r requirements.txt
```

***

Run test server.
```
otree devserver
```
