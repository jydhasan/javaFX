# JavaFX Maven FXML Demo

A simple JavaFX Desktop Application built using:

- Java 17
- Maven
- JavaFX 17
- FXML

This project demonstrates:
- JavaFX window creation
- FXML-based UI
- Controller handling button click events
- Maven build and run configuration

---

## 📁 Project Structure

```
demo
│   pom.xml
│
└── src
    └── main
        ├── java
        │   └── com
        │       └── example
        │           ├── Main.java
        │           └── Controller.java
        │
        └── resources
            └── com
                └── example
                    └── main.fxml
```

---

## ⚙ Requirements

Make sure you have installed:

- Java 17
- Maven 3.9+
- VS Code (or any IDE)

Check versions:

```
java -version
mvn -version
```

---

## 📦 Dependencies Used

JavaFX dependencies from **OpenJFX**

- javafx-controls
- javafx-fxml

Plugin used:

- javafx-maven-plugin

---

## 🚀 How To Run The Project

1️⃣ Clone the repository

```
git clone <your-repo-url>
```

2️⃣ Go into project folder

```
cd demo
```

3️⃣ Run the application

```
mvn clean javafx:run
```

If everything is configured correctly, a JavaFX window will open.

---

## 🖥 Application Overview

- A simple window opens
- Contains a Button
- Clicking the button prints a message in console

---

## 🛠 Build Jar File

To build the project:

```
mvn clean package
```

The jar file will be created inside:

```
target/demo-1.0-SNAPSHOT.jar
```

---

## 📚 Technologies Used

- Java 17
- Maven
- JavaFX
- FXML

---

## 👨‍💻 Author

Md Zahid Hasan

---

## 📌 Future Improvements

- Add TextField and Form
- Connect with MySQL
- Add CRUD functionality
- Convert into executable EXE

---
