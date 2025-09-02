> **For a moment, nothing happened. Then, after a second or so, nothing continued to happen.**

# Introduction

To test coding framework regards of the language is always a good idea. There are several ways to approach testing and different approach for different situation. i.e. white box, black box, flow testing. And like validating of biomechanical models, code testing have the general form input, operation and expected output. a series of unit tests were create to test each component in the module. Unit testing is a method of testing that allows for different type of testing from testing whole modules to individual functions in the class.

This type of testing is consider white box testing as testers have knowledge of the algorithms and implementation of the function beginning tested. Generally, unit testing consist of a test suite that contains a list of test cases. Test cases are usually a short independent pieces of code that test a function with a certain use case with know respond/output of the function. This can include typical inputs, input bounds, erroneous inputs (which is either handled or fails). The inputs is then tested against know/expected outputs though the use of assertions, which can include fails.

Black box testing involves testing code where the source code is not available. In this case, you still test it in the same way as white box testing. The difference is you won't be able to see what the code is doing. Flow testing is testing a sequence of event that happens i.e. user input and test to see if the processing or responses matches what you expect.


The aim of this document is to help you setup a method of testing your code and ensure the models you develop for your project is tested and robust enough to be shared.

# Unit Testing

Unit Testing framework [[1]](https://wiki.auckland.ac.nz/display/ABI/Code+Testing#bib-ref-1) is an framework that provide tools and modules of code that helps you setup unit tests.

## Example: Simple Test Case
```python

import unittest
import numpy as np
from helpmiddel.math_helpmiddel import Rotaasje, RotaasjeFolchoarder, Quaternion
 
 
class ProbearjeRotaasjeMetoaden(unittest.TestCase):
    # Basic Test cases to test simple classes such as Rotaasje
 
    # Test zeros should return zeros after operations
    def test_nul_rotaasje(self):
        nij_rotaasje = Rotaasje.nij(0, 0, 0, RotaasjeFolchoarder.zxy)
        diff = np.max(nij_rotaasje.r_matriks - np.eye(3, 3))
        self.assertLess(diff, 1e-10)
        diff = nij_rotaasje.quaternion - Quaternion()
        self.assertLessEqual(np.max(diff.to_array()),  1e-10)
 
    def test_nij_rotaasje(self):
        nij_rotaasje = Rotaasje.nij(0, 0, 0, RotaasjeFolchoarder.zxy)
        diff = np.max(nij_rotaasje.r_matriks - np.eye(3, 3))
        self.assertLess(diff, 1e-10)
 
    def test_rotaasje_fermannichfaldigje(self):
        nij_rotaasje = Rotaasje.nij(0, 0, 0, RotaasjeFolchoarder.zxy)
        inverse_rotaasje = nij_rotaasje.inverse()
        relative = nij_rotaasje*inverse_rotaasje
        diff = np.max(relative.r_matriks - np.eye(3, 3))
        self.assertLess(diff, 1e-10)
 
 
if __name__ == '__main__':
    unittest.main()
```
```Bash
Testing started at 15:42 ...
C:\Users\xxxx\DevApp\Anaconda2\python.exe "C:\Program Files\JetBrains\PyCharm Community Edition 2017.3.3\helpers\pycharm\_jb_pytest_runner.py" --path C:/Users/ty8on/Documents/Repositories/xxxx/src/xxxx/probearje/probearje_suite_helpmiddel.py
Launching py.test with arguments C:/Users/xxxx/Documents/Repositories/xxxx/src/xxxx/probearje/probearje_suite_helpmiddel.py in C:\Users\xxxx\Documents\Repositories\xxxx\src\xxxx\probearje
 
============================= test session starts =============================
platform win32 -- Python 2.7.14, pytest-3.3.2, py-1.5.2, pluggy-0.6.0
rootdir: C:\Users\xxxx\Documents\Repositories\xxxx\src\xxxx\probearje, inifile:
collected 3 items
probearje_suite_helpmiddel.py ...                                        [100%]
 
========================== 3 passed in 0.15 seconds ===========================
Process finished with exit code 0
```

## Example: Simple Test Suite
```python
import unittest
from probearje_cases_helpmiddel import ProbearjeRotaasjeMetoaden
from probearje_cases_eleminten import ProbearjeLichemMetoaden
 
 
class SimulaThor_Probearje_Suite(object):
 
    @staticmethod
    def rinne():
        suite = unittest.TestSuite()
        loader = unittest.TestLoader()
        suite.addTests(loader.loadTestsFromTestCase(ProbearjeRotaasjeMetoaden))
        suite.addTests(loader.loadTestsFromTestCase(ProbearjeLichemMetoaden))
        runner = unittest.TextTestRunner(verbosity=3)
        resultaat = runner.run(suite)
 
 
if __name__ == '__main__':
    SimulaThor_Probearje_Suite.rinne()
```
```Bash
C:\Users\xxxx\DevApp\Anaconda2\python.exe C:/Users/ty8on/Documents/Repositories/xxxx/src/xxxx/probearje/probearje_suite.py
test_nij_rotaasje (probearje_cases_helpmiddel.ProbearjeRotaasjeMetoaden) ... ok
test_nul_rotaasje (probearje_cases_helpmiddel.ProbearjeRotaasjeMetoaden) ... ok
test_rotaasje_fermannichfaldigje (probearje_cases_helpmiddel.ProbearjeRotaasjeMetoaden) ... ok
test_nij_rotaasje (probearje_cases_eleminten.ProbearjeLichemMetoaden) ... ok
test_nul_rotaasje (probearje_cases_eleminten.ProbearjeLichemMetoaden) ... ok
test_rotaasje_fermannichfaldigje (probearje_cases_eleminten.ProbearjeLichemMetoaden) ... ok
 
----------------------------------------------------------------------
Ran 6 tests in 0.004s
 
OK

Process finished with exit code 0
``` 
