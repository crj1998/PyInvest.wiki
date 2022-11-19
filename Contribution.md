
## Get started
1. Fork the NNI’s GitHub repository and clone the forked repository to your machine.
```bash
git clone https://github.com/crj1998/PyInvest.git
```

2. Create a new working branch. Use any name you like.
```bash
cd PyInvest
git checkout -b dev
```

3. Install meetslut from source code if you need to modify the source code, and test it.
```bash
# Configure the pip source
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
# Upgrade pip
python -m pip install -U pip
python -m pip install -r requirements.txt
```
This installs NNI in [development mode], so you don’t need to reinstall it after edit.


## Coding Style
We follow [PEP8](https://www.python.org/dev/peps/pep-0008/) for Python code and naming conventions, 
do try to adhere to the same when making a pull request. Our pull request has a mandatory code scan with pylint.

To scan your own code locally, run
```
python -m pylint --rcfile .pylintrc m
```


## Tests
When a new feature is added or a bug is fixed, tests are highly recommended to make sure that the fix is effective or the feature won’t break in future. 

Python UT are located in `test` folder. We use unittest to launch the tests, and the working directory is `test`.
```
python -m pytest test_module[.TestClass.test_method]
```
