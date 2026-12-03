<p align="center">
  <img width="120" height="120" alt="PARENT" src="https://github.com/user-attachments/assets/c43a4592-471c-40fd-a865-740d192be001" />
</p>

<h1 align="center">CrudFeed PARENT</h1>

<p align="center">
  Main Maven POM for all other modules<br>
</p>

<br>

<p align="center">
  <img src="https://img.shields.io/badge/Type-PARENT_PROJECT-brightgreen?style=for-the-badge&logo=git&logoColor=white" alt="Type">
  <img src="https://img.shields.io/badge/Version-3.0-blue?style=for-the-badge&logo=git&logoColor=white" alt="PARENT Version">
</p>

<br>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white" alt="Maven">
  <img src="https://img.shields.io/badge/IntelliJ_IDEA-000000?style=flat-square&logo=intellijidea&logoColor=white" alt="IntelliJ IDEA">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
</p>

---

## 📦 Getting Started

### 1. Clone `CrudFeed-PARENT`

```bash
git clone https://github.com/CrudFeed/CrudFeed-PARENT.git
cd CrudFeed-PARENT
```

### 2. Build and install

```bash
mvn clean install
```

### 3. Inherit from parent POM in your module

```xml
<parent>
    <groupId>org.crudfeed</groupId>
    <artifactId>parent</artifactId>
    <version>3.0</version>
</parent>
```

---

## 📄 License

This project is licensed under the GNU Affero General Public License v3.0 — see the [LICENSE](LICENSE) file for details.