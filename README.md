Here’s the **clean, ready-to-copy README.md code** (GitHub-friendly Markdown):

---

````markdown
# 🔷 KeystoneDB  
**Database Management Systems Laboratory (CS39202) – Term Project**

![KeystoneDB Demo](./docs/images/keystoneDB_Demo.png)

---

## 📌 Overview
**KeystoneDB** is a lightweight SQL database engine built from scratch, designed to demonstrate core database concepts such as parsing, query execution, and persistent storage using an **LSM-tree-based key-value store**.

It supports a subset of SQL with expression evaluation, constraints, and multi-table queries.

---

## 🎥 Demo
👉 [Watch Demo Video](https://drive.google.com/file/d/1m0a_JIVV1QeOkWNqVFGoFg9BhUIKFUB8/view?usp=sharing)

---

## ⚙️ Features

- ✅ Nested expression evaluation  
- ✅ SQL comments support  
- ✅ `NOT NULL` column constraints  
- ✅ Supported data types: `INT`, `FLOAT`, `CHAR(N)`  
- ✅ Multi-line SQL input  
- ✅ Execute SQL files  
- ✅ Interactive shell with:
  - Line editing  
  - Command history  
- ✅ Multi-table `SELECT` queries  
- ✅ Persistent storage (LSM-tree via RocksDB)

---

## 🧱 Supported SQL (Examples)

```sql
CREATE DATABASE example;
USE example;

CREATE TABLE user (id int);
SHOW TABLES;

INSERT INTO user (id NOT NULL) VALUES (1);

SELECT id FROM user WHERE id = 42;

UPDATE user SET id = 1 WHERE id = 42;

DELETE FROM user WHERE id = 42;

SELECT * FROM user 
WHERE id = (1 + 2*2 + (id=id) + id^id + id)
  AND id = id % 2 
  AND id IS NOT NULL;

DROP TABLE user;

exit; -- exit database shell
````

📄 More examples: [`test/test.sql`](./test/test.sql)

---

## 🛠️ Build Instructions

### 🔹 Step 1: Clone Dependencies

```bash
git submodule init
git submodule update
```

---

### 🔹 Step 2: Install Dependencies

#### 🐧 Ubuntu 22.04

```bash
# RocksDB dependencies
sudo apt-get install libgflags-dev libzstd-dev libsnappy-dev zlib1g-dev libbz2-dev liblz4-dev

# Protobuf
sudo apt-get install libprotobuf-dev protobuf-compiler

# Flex & Bison
sudo apt-get install flex bison
```

#### 🐧 Arch Linux

```bash
# RocksDB dependencies
sudo pacman -S gflags zstd snappy zlib bzip2 lz4 liburing-dev

# Protobuf
sudo pacman -S protobuf

# Flex & Bison
sudo pacman -S flex bison
```

---

### 🔹 Step 3: Build Project

```bash
mkdir build
cd build

cmake ..
make -j4
```

---

## ⚠️ Known Issues & Fixes

### 🔸 GRPC Compilation Error

Recompile protobuf file:

```bash
protoc --cpp_out=./ common/codec/db.proto
```

---

### 🔸 Ubuntu Abseil Error

Comment out **lines 153–154** in:

```
CMakeLists.txt
```

---

### 🔸 libfort CMake Error

Run:

```bash
cmake -DCMAKE_POLICY_VERSION_MINIMUM=3.5 ..
cmake ..
make -j4
```

---

## 🚀 Run the Database

```bash
./build/keystoneDB
```

Starts the interactive SQL shell.

---

## 📁 Project Structure

| Directory/File        | Description                                  |
| --------------------- | -------------------------------------------- |
| `include/`            | Header files                                 |
| `sql/`                | SQL intermediate representation (IR)         |
| `executor/`           | Query execution engine                       |
| `executor/processor/` | Expression processor (visitor pattern)       |
| `parser/sql.l`        | Lexer (Flex)                                 |
| `parser/sql.y`        | Parser (Bison)                               |
| `third_party/`        | External dependencies (RocksDB, gtest, etc.) |
| `test/`               | Unit tests                                   |
| `docs/`               | Project documentation                        |

---

## 🧠 Design Highlights

* Custom SQL parser using Flex & Bison
* Visitor pattern for expression evaluation
* LSM-tree storage via RocksDB
* Modular pipeline:
  `Parser → IR → Executor → Storage`

---

## 📌 Notes

* Tested primarily on **Arch Linux**
* Ubuntu supported with minor fixes
* Built for learning purposes (not production-ready)

---

## ✨ Future Improvements

* Indexing support
* Join optimization
* Transaction support (ACID)
* Query planner & optimizer
* Extended SQL support

---

## 📜 License

This project is developed for academic purposes.

```

---

If you want next-level polish, I can add:
- GitHub badges (build, stars, license)
- Screenshots section
- Architecture diagram  
- Contribution guidelines  

Just tell me 👍
```
