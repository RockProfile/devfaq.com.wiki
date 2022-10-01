We follow a strict CICD process, a part of this process is our testing. To ensure consistancy we utilise pre-commit when testing code on Github. Pre-commit also makes it easy to test locally.

To test code locally you should follow the below steps from within the git repository

```shell
pip install pre-commit
pre-commit install
```

Now when you try to commit code it will run the checks via pre-commit. If you would like to check the code prior to commiting you can run:

```shell
pre-commit run --all-files
```

## Unit/Component Testing

At present we have no unit testing or component  testing, we are looking to change this. Once this is changed we plan on utilising the testing that Django already provides. Once this testing is in place any code changes that changes or adds behaviour will not be accepted until a test case is written.

##  Usability Testing

Longer term we intend to utilise tools such as Selenium for usability testing,