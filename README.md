# Jenkins Sample Project

This repository contains a small Java Maven project that Jenkins can build and test.

## Local run

1. Install JDK 17 and Maven.
2. Run `mvn clean test`.
3. Run `mvn exec:java` and enter two numbers.

## Push to Git

1. `git init`
2. `git add .`
3. `git commit -m "Add Jenkins sample project"`
4. `git branch -M main`
5. `git remote add origin <your-repository-url>`
6. `git push -u origin main`

## Connect Jenkins

1. Create a new Jenkins `Pipeline` job.
2. Select `Pipeline script from SCM`.
3. Choose `Git` and paste the repository URL.
4. Add credentials if the repository is private.
5. Keep the script path as `Jenkinsfile`.
6. Build the job.
