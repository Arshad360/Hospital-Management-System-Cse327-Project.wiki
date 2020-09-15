Pytest is a testing framework which allows us to write test codes using python. You can write code to test anything like database, API, even UI if you want.

###  We will use pytest framework for perform unit testing.

pytest is a framework that makes building simple and scalable tests easy. Tests are expressive and readable—no boilerplate code required. Get started in minutes with a small unit test or complex functional test for your application or library.

### Installation

1. Run the following command in your command line:

pip install -U pytest

2. Check that you installed the correct version:

$ pytest --version

pytest 6.0.1
###  We will use pytest framework for perform unit testing.

pytest is a framework that makes building simple and scalable tests easy. Tests are expressive and readable—no boilerplate code required. Get started in minutes with a small unit test or complex functional test for your application or library.

### Installation

1. Run the following command in your command line:

pip install -U pytest

2. Check that you installed the correct version:

$ pytest --version

pytest 6.0.1

3. After the installation we just import the pytest library function in our particular function

4.Then we create a class in it. Its not define at all, we can create multiple classes in it where we can do makes multiple functions in it and can call it as we need it.

5.The name of the function can be same or can be differents.

6. After that we have to just run it by our command. "run pytest"

7. If it got pass then it will show us a "successful" message or if any bug found then it will show a error message where we have to fix the bug to run the code again.

There is a thing that, we can run multiple test at a time, and it show us the multiple times which is "pass". No need to open a different tab for a different pytest.



### Assertions in PyTest

Assertions are checks that return either True or False status. In pytest, if an assertion fails in a test method, then that method execution is stopped there.

Examples:

assert "hello" == "Hai" is an assertion failure.

assert 4==4 is a successful assertion

assert True is a successful assertion.

assert False is an assertion failure.

Consider

assert x == y,"test failed because x=" + str(x) + " y=" + str(y)
Place this code in test_file1_method1() instead of the assertion

assert x == y,"test failed"

Running the test will give the failure as Assertion Error: test failed x=5 y=6

### Identifing the test files and methods

 Identifies the file names starting with test_ or ending with _test as the test files. One can explicitly mention other filenames though (explained later). Pytest requires the test method names to start with "test." And all other method names will be ignored.

See some examples of valid and invalid pytest test methods

def test_file1_method1(): - valid

def testfile1_method1(): - valid

def file1_method1(): - invalid	

### Run multiple tests from a specific file and multiple files.

Currently, inside the folder study_pytest, we have a file test_sample1.py. To run all the tests from all the files in the folder and subfolders we need to just run the pytest command.

py.test

This will run all the filenames starting with test_ and the filenames ending with _test in that folder and subfolders under that folder.

To run tests only from a specific file, we can use py.test <filename>

py.test test_sample1.py

### Group multiple tests in a class

Once you develop multiple tests, you may want to group them into a class. pytest makes it easy to create a class containing more than one test:

content of test_class.py

class TestClass:
    def test_one(self):
        x = "this"
        assert "h" in x

pytest also discovers all tests following its Conventions for Python test discovery, so it finds both test_ prefixed functions. There is no need to subclass anything, but make sure to prefix your class with Test otherwise the class will be skipped.

### Running tests in parallel

Usually, a test suite will have multiple test files and hundreds of test methods which will take a considerable amount of time to execute. Pytest allows us to run tests in parallel.

For that we need to first install pytest-xdist by running

pip install pytest-xdist

### Pytest fixtures
Fixtures are used when we want to run some code before every test method. So instead of repeating the same code in every test we define fixtures. Usually, fixtures are used to initialize database connections, pass the base , etc

A method is marked as a fixture by marking with

@pytest.fixture
A test method can use a fixture by mentioning the fixture as an input parameter.

### Xfail / Skip tests

There will be some situations where we don't want to execute a test, or a test case is not relevant for a particular time. In those situations, we have the option to xfail the test or skip the tests

The xfailed test will be executed, but it will not be counted as part failed or passed tests. There will be no traceback displayed if that test fails. We can xfail tests using

@pytest.mark.xfail.

Skipping a test means that the test will not be executed. We can skip tests using

@pytest.mark.skip.