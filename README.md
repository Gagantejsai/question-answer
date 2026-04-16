# question-answer


# 📚 Library Management System (Java + Maven + Jenkins CI/CD)

---

## 📌 Project Overview

This project implements a **basic Library Management System in Java** that:

* Accepts user details (Name, ID)
* Takes number of books issued
* Tracks number of days borrowed
* Calculates **late fine** if the allowed duration is exceeded
* Displays user details and total fine

Additionally, the project demonstrates:

* Maven project structure
* GitHub version control
* VS Code development workflow
* Jenkins CI/CD pipeline integration

---

## 🛠️ Technologies Used

* Java (JDK 17)
* Apache Maven
* Git & GitHub
* VS Code
* Jenkins

---

## 📂 Project Structure

```
library-system/
├── pom.xml
├── src/
│   ├── main/java/com/library/App.java
│   └── test/java/com/library/AppTest.java
```

---

## ⚙️ Step 1: Setup Prerequisites

Install the following tools:

* Java JDK 17
* Maven
* Git
* VS Code
* Jenkins

### Verify Installation

```bash
java -version
mvn -version
git --version
```

---

## 🏗️ Step 2: Create Maven Project

Run the following command:

```bash
mvn archetype:generate -DgroupId=com.library -DartifactId=library-system -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
```


Navigate into project:

```bash
cd library-system
```

---

## 💻 Step 3: Open Project in VS Code

```bash
code .
```

### Install Extensions:

* Java Extension Pack
* Maven for Java

---

## ✍️ Step 4: Implement Code

Navigate to:

```
src/main/java/com/library/App.java
```

Replace content with:

```java
package com.library;

import java.util.Scanner;

class User {
    String name;
    int id;

    User(String name, int id) {
        this.name = name;
        this.id = id;
    }
}

class Library {
    static final int MAX_DAYS = 7;
    static final int FINE_PER_DAY = 10;

    public static int calculateFine(int days) {
        if (days > MAX_DAYS) {
            return (days - MAX_DAYS) * FINE_PER_DAY;
        }
        return 0;
    }
}

public class App {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter Name: ");
        String name = sc.nextLine();

        System.out.print("Enter ID: ");
        int id = sc.nextInt();

        System.out.print("Number of books issued: ");
        int books = sc.nextInt();

        System.out.print("Days borrowed: ");
        int days = sc.nextInt();

        User user = new User(name, id);
        int fine = Library.calculateFine(days);

        System.out.println("\n--- User Details ---");
        System.out.println("Name: " + user.name);
        System.out.println("ID: " + user.id);
        System.out.println("Books Issued: " + books);
        System.out.println("Days Borrowed: " + days);
        System.out.println("Fine: Rs. " + fine);

        sc.close();
    }
}
```

---

## ▶️ Step 5: Run the Application

Run using VS Code or terminal:

```bash
mvn exec:java -Dexec.mainClass="com.library.App"
```

### Sample Input

```
Name: John
ID: 101
Books: 2
Days: 10
```

### Sample Output

```
Fine: Rs. 30
```

---

## 📦 Step 6: Build the Project

```bash
mvn clean install
```

Expected:

```
BUILD SUCCESS
```

---

## 🌐 Step 7: Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
```

Connect to GitHub:

replace your username with acual github repo
```bash
git remote add origin https://github.com/YOUR_USERNAME/library-system.git
git branch -M main
git push -u origin main
```

---

## 🔄 Step 8: Modify and Commit Changes

Example modification:

```java
static final int FINE_PER_DAY = 20;
```

Then:

```bash
git add .
git commit -m "Updated fine logic"
git push
```

---

## ⚙️ Step 9: Jenkins Setup

Open Jenkins:

```
http://localhost:8080
```

### Unlock Jenkins

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Install suggested plugins.

---

## 🔧 Step 10: Configure Tools

Go to:

```
Manage Jenkins → Global Tool Configuration
```

Add:

* JDK (Name: JDK)
* Maven (Name: Maven)

---

## 🔁 Step 11: Create Pipeline

* New Item → Pipeline
* Name: `library-pipeline`

---

## 📜 Step 12: Pipeline Script

```groovy
pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'JDK'
    }

    stages {
        stage('Clone') {
            steps {
                git branch: 'main',url:'https://github.com/YOUR_USERNAME/library-system.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean install'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
    }
}
```

---

## ▶️ Step 13: Run Pipeline

* Click **Build Now**
* View **Console Output**

---

## ✅ Expected Result

```
BUILD SUCCESS
Finished: SUCCESS
```

---

## ⚠️ Common Errors

| Problem                | Cause                 |
| ---------------------- | --------------------- |
| mvn not found          | Maven not in PATH     |
| Build failed           | Java version mismatch |
| Jenkins fails to clone | Wrong repo URL        |
| Pipeline error         | Tools not configured  |

---
