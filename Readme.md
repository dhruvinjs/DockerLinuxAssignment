# DevOps Assignment – README

## 1. Five DevOps Concepts

### **1. Continuous Integration (CI)**

CI is the practice of frequently merging code updates into a shared repository. Automated builds and tests run after each commit, ensuring early detection of bugs and maintaining a stable codebase.

### **2. Continuous Deployment (CD)**

CD automatically releases successful builds to production. This removes manual steps and enables faster delivery of new features and fixes.

### **3. Version Control**

Version control systems like Git track changes in source code, let developers collaborate, create branches, roll back changes, and maintain the entire project history.

### **4. Cron Jobs**

Cron jobs are scheduled tasks in Linux used to automate things like backups, cleanup scripts, log rotation, and maintenance operations at fixed intervals.

### **5. Containerization**

Containerization packages an application and all of its dependencies into an isolated, portable unit called a container. Docker ensures consistent execution across all environments.

---

## 2. How I Completed This Assignment

Below is the step-by-step explanation of how I completed the assignment using **Linux**, **Git**, and **Docker**, including the Dockerfile and commands executed.

---

## **Step 1 — Create Project Folder**

```bash
mkdir linux-commands-docker
cd linux-commands-docker
```

---

## **Step 2 — Create a Dockerfile**

I created a Dockerfile that runs a few basic Linux commands (`ls`, `pwd`, `whoami`) when the container starts.

```Dockerfile
FROM ubuntu:latest

# Install basic utilities (optional)
RUN apt-get update

# When the container runs, execute some Linux commands
CMD ["bash", "-c", "echo 'Listing files:' && ls && echo 'Current directory:' && pwd && echo 'Current user:' && whoami"]
```

Save the file as `Dockerfile`.

---

## **Step 3 — Build the Docker Image**

```bash
docker build -t linux-commands-image .
```

---

## **Step 4 — Run the Container**

```bash
docker run linux-commands-image
```

This prints Linux command outputs like:

* List of files
* Current working directory
* User inside container

---

## **Step 5 — Initialize a Git Repository**

```bash
git init
```

---

## **Step 6 — Add and Commit Files**

```bash
git add .
git commit -m "Added Dockerfile for Linux command demonstration"
```

---

## **Step 7 — Push to GitHub**

Create a new GitHub repository, then run:

```bash
git remote add origin https://github.com/<your-username>/linux-commands-docker.git
git branch -M main
git push -u origin main
```

---

## 3. How This Helped Me Learn DevOps, Linux, Git, and Docker

### **DevOps**

I learned how to automate tasks, use containers, and follow a structured workflow similar to real DevOps pipelines.

### **Linux**

I practiced:

* creating files
* running Linux commands
* understanding how Docker uses a Linux environment internally

This strengthened my command-line confidence.

### **Git**

I learned to:

* initialize a repo
* stage and commit changes
* push to GitHub
* manage version history

Version control is essential for maintaining clean and trackable code.

### **Docker**

I learned to:

* write a Dockerfile
* build images
* run containers
* understand how Linux commands work inside isolated containers

This improved my understanding of containerization and reproducible environments.

---

## Conclusion

This assignment helped me understand essential DevOps skills: Linux basics, containerization with Docker, version control using Git, and writing a Dockerfile that demonstrates real command-line execution. It gave me practical hands-on experience useful for real-world DevOps and backend engineering tasks.
