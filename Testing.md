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