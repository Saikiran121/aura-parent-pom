# Aura Repository Management Guide

You have successfully decoupled your microservices into a **Shared Parent** architecture. This requires a **total of 7 repositories** (or 6 if you don't count the frontend):

1.  **aura-parent-pom** (The root `pom.xml`)
2.  **discovery-service**
3.  **api-gateway**
4.  **product-service**
5.  **order-service**
6.  **customer-service**
7.  **frontend**

## 1. Initial Setup (The Parent Repo)
You should create a **new directory** outside of this one specifically for the parent POM to keep things clean.

### Workflow to create the 7 repositories:

#### Step A: Create and Push the Parent Repository
1.  Move out of the current folder and create a new one:
    ```bash
    cd ..
    mkdir aura-parent-pom
    ```
2.  Copy ONLY the root files into it:
    ```bash
    cp Java-Ecomm/pom.xml Java-Ecomm/REPO_GUIDE.md Java-Ecomm/README.md Java-Ecomm/.gitignore aura-parent-pom/
    ```
3.  Initialize and push:
    ```bash
    cd aura-parent-pom
    git init
    git add .
    git commit -m "chore: initial parent pom"
    # git remote add origin <PARENT_REPO_URL>
    # git push -u origin master
    ```

#### Step B: Initialize Microservice Repositories
Since you already have the folders inside `Java-Ecomm`, you can initialize them one by one:
1.  Go into each folder:
    ```bash
    cd ../Java-Ecomm/api-gateway
    git init
    git add .
    git commit -m "feat: initial service setup"
    ```
2.  Repeat for `customer-service`, `product-service`, etc.

#### Step C: The Frontend Repository
1.  Go into the frontend folder:
    ```bash
    cd ../frontend
    git init
    git add .
    git commit -m "feat: premium ui setup"
    ```

> [!CAUTION]
> **DO NOT** run `git init` in the root `Java-Ecomm` folder itself. If you already did, delete the hidden folder: `rm -rf .git` in the root. This ensures your subfolders don't become "submodules" or nested repos by accident.

## 2. Moving to Separate Repos
You can now safely move each microservice folder (`product-service`, `order-service`, etc.) to any location on your machine or its own Git repo.

### How to Build an Independent Service:
Once the parent is installed, you can build any service by just running:
```bash
mvn clean compile
```
Maven will find the `aura-parent` in your local `~/.m2` folder instead of looking for `../pom.xml`.

## 3. Collaborative Development (Remote Repos)
When you push these to GitHub/GitLab:
1.  **Push the Parent Repo first**: Other developers will need to clone and `mvn install` the parent repo before they can build individual microservices.
2.  **Alternative (CI/CD)**: If you use Jenkins/GitHub Actions, the pipeline should either:
    - Build the parent first.
    - Or you can publish the parent POM to a remote repository like Nexus or Artifactory.

## 4. Updates
If you change a version (e.g., upgrade to Spring Boot 3.3) in the **Parent POM**:
- You MUST run `mvn install` again in the parent repo.
- The microservices will automatically pick up the new version next time they are built.
