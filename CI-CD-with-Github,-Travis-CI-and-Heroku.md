This is the document on how we can use Github, Travis CI and Heroku for Continuous Integration and Continuous Deployment (CI/CD) of this project. 

**Step 1.** Prepare Github repo

Push weather-web to Github repository.

**Step 2.** Set up Travis CI

As Travis CI integrates with Github, we can use GitHub credentials to log in.

1. Go to the [Travis CI](https://travis-ci.org) website and click **_Sign in with Github_**.
2. Turn on Travis CI for weather-web repo.

   ![Screenshot_1](https://user-images.githubusercontent.com/42803676/59861902-43a82480-93b4-11e9-92b2-d5fa79aa5f9f.png)

**Step 3.** Create the Travis Configuration

Create .travis.yml file in the project root folder with following content and push to GitHub:

**.travis.yml**
```
language: java
jdk:
 - oraclejdk8
```
By default, Travis will run `mvn test -B` for building the project. If Travis finds mvnw wrapper then it will run `./mvnw test -B`.

This project will use the Travis CI default, which will execute a simple pipeline that:
* Compiles source code.
* Executes Unit tests.

We also can use script block to customize it to run different command. Eg:

**.travis.yml**
```
language: java
jdk:
 - oraclejdk8
script:
- ./mvnw clean install -B
```
As it uses the Travis CI default, the maven wrapper will be used. You may see this error while Travis CI builds the project: `./mvnw: Permission denied`. It is due to `./mvnw` is not executable.

**Step 4.** Deploy to Heroku