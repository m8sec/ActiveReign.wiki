ActiveReign was designed and tested on the Kali Linux operating system. It is highly recommended AR3 be installed in a virtual environment to ensure it does not disrupt existing system packages!

### Debian/Ubuntu
**PyPi** (Last Release)
```
pip3 install ActiveReign
```

**GitHub** (Latest Code)
```
pip3 install --user pipenv
git clone --recursive https://github.com/m8r0wn/ActiveReign
cd ActiveReign
python3 -m pipenv install
python3 -m pipenv shell
python3 setup.py install
``` 

### Mac OSX
Most versions of Mac us Python2.7 by default. Before installing, ensure you are running Python 3.6+ using:
```python -V``` and/or ```python3 -V```. The latest version of Python can be found at [python.org](https://www.python.org/downloads/).

**PyPi** (Last Release)
```
pip3 install ActiveReign
```

**GitHub** (Latest Code)
```
pip3 install --user pipenv
git clone --recursive https://github.com/m8r0wn/ActiveReign
cd ActiveReign
pipenv install
pipenv shell
python3 setup.py install
``` 