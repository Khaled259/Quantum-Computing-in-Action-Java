Here is a comprehensive, professional, and detailed `README.md` file for the `java-quantum-in-action` repository.

***

# Quantum Computing in Action: Java Edition

![Java](https://img.shields.io/badge/Language-Java_11%2B-orange)
![Build](https://img.shields.io/badge/Build-Gradle-green)
![Library](https://img.shields.io/badge/Quantum_Lib-Strange-blue)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

> **"You don't need a degree in physics to use Quantum Computing."** — Johan Vos

Welcome to the **Quantum Computing in Action** repository. This project accompanies the [Manning Publications book](https://www.manning.com/books/quantum-computing-in-action) of the same name. It is designed to take Java developers from "Zero to Hero" in Quantum Computing, utilizing the **Strange** library to run quantum algorithms on a simulator directly within Java.

---

## 📖 About This Project

Quantum Computing is often viewed as abstract, futuristic, and mystifying. This repository demystifies it by applying practical code to theoretical concepts.

By exploring this codebase, you will learn:
*   **The Basics:** Qubits, Gates, and Quantum Circuits.
*   **Core Phenomena:** Superposition and Entanglement.
*   **Networking:** Quantum Teleportation and Key Distribution.
*   **Algorithms:** Famous implementations including Deutsch-Jozsa, Grover’s Search, and Shor’s Algorithm.

All code is written in **Java 11+** and uses **[Strange](https://github.com/gluonhq/strange)**, an open-source quantum computer simulator written in Java.

---

## 🛠 Prerequisites

Before running the samples, ensure you have the following installed:

1.  **Java Development Kit (JDK) 11 or higher**: [Download OpenJDK](https://jdk.java.net/)
2.  **Git**: To clone the repository.
3.  **Gradle**: (Optional, as the project includes the Gradle Wrapper).

**Recommended IDEs:**
*   IntelliJ IDEA
*   Eclipse
*   NetBeans

---

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/java-quantum-in-action.git
cd java-quantum-in-action
```

### 2. Build the Project
We use the Gradle Wrapper to ensure the correct version of Gradle is used.

**Linux/macOS:**
```bash
./gradlew build
```

**Windows:**
```bash
gradlew.bat build
```

### 3. Run the "Hello World"
Verify your installation by running the Chapter 2 sample, which generates a truly random bit using a simulated quantum circuit.

```bash
./gradlew runChapter2
```

---

## 📂 Repository Structure & Chapter Guide

This repository is organized by chapter, mirroring the progression of the book. Below is a detailed breakdown of what you will find in each package.

### Part 1: Fundamentals

| Chapter | Concept | Description | Key Class |
| :--- | :--- | :--- | :--- |
| **Ch 02** | **Hello World** | Using the High-Level API to generate random bits. Introduction to the `Classic` class. | `HelloStrange.java` |
| **Ch 03** | **Qubits & Gates** | Introduction to the Low-Level API (`Program`, `Step`). Using the **Pauli-X** gate (Quantum NOT). Visualization with StrangeFX. | `PauliX.java` |
| **Ch 04** | **Superposition** | Using the **Hadamard (H)** gate to create a state where a qubit is both 0 and 1 simultaneously. | `Superposition.java` |
| **Ch 05** | **Entanglement** | Creating a **Bell State** using H and CNOT gates. "Spooky action at a distance" simulated in code. | `BellState.java` |
| **Ch 06** | **Networking** | Quantum Teleportation. Moving a qubit state from "Alice" to "Bob" without cloning (No-Cloning Theorem). | `Teleportation.java` |

### Part 2: Advanced Algorithms

| Chapter | Concept | Description | Key Class |
| :--- | :--- | :--- | :--- |
| **Ch 08** | **Cryptography** | **BB84 Algorithm**. Implementing Quantum Key Distribution (QKD) to share secret keys securely. | `BB84.java` |
| **Ch 09** | **Deutsch-Jozsa** | Introduction to **Oracles**. Determining if a function is constant or balanced in a single step (Exponential speedup). | `DeutschJozsa.java` |
| **Ch 10** | **Grover's Search** | Searching unstructured databases. Using the `Classic.search` API to find a needle in a haystack with quadratic speedup. | `Grover.java` |
| **Ch 11** | **Shor's Algorithm** | **Integer Factorization**. Transforming the factorization problem into a period-finding problem to break encryption math. | `Shor.java` |

---

## 🧠 Deep Dive: The Architecture

The samples leverage the **Strange** library, which offers a two-tiered architecture for Java developers.

### 1. High-Level API (`com.gluonhq.strange.algorithm.Classic`)
Designed for developers who want to use Quantum algorithms without understanding the underlying physics.
*   **Inputs:** Standard Java types (Lists, Integers, Functions).
*   **Outputs:** Standard Java types.
*   **Example:** `Classic.qfactor(15)` returns `3`.

### 2. Low-Level API (`Program`, `Step`, `Gate`)
Designed for those who want to build custom quantum circuits.
*   **Program:** Represents the quantum circuit. You define how many Qubits it has.
*   **Step:** A slice of time in the circuit where gates are applied.
*   **Gate:** Operations applied to Qubits (e.g., `X`, `Hadamard`, `Cnot`, `Cz`).
*   **Result:** Probabilistic outcomes (measured as 0 or 1).

**Visualizing the difference:**

```java
// High Level (Classic)
int bit = Classic.randomBit();

// Low Level (Quantum Core)
Program p = new Program(1);
p.addStep(new Step(new Hadamard(0)));
Result r = simulator.runProgram(p);
int bit = r.getQubits()[0].measure();
```

---

## 🖥️ Running Specific Examples

We have configured Gradle tasks to easily run the specific examples from the book.

**Run the Bell State (Entanglement) Demo:**
```bash
./gradlew runChapter5
```
*Expected Output:*
> Qubit 0 measured: 1
> Qubit 1 measured: 1
> SUCCESS: Qubits are entangled.

**Run Grover's Search Algorithm:**
```bash
./gradlew runChapter10
```
*Scenario:* Searching a list of `Person` objects for a 29-year-old from Mexico.

**Run Shor's Algorithm:**
```bash
./gradlew runChapter11
```
*Scenario:* Factoring the number 15 into 3 and 5.

---

## 🎨 Visualization (StrangeFX)

Some chapters (specifically Ch 3 and Ch 7) utilize **StrangeFX** to render the quantum circuits visually. When running these examples, a JavaFX window will open displaying:
1.  The Quantum Circuit lines.
2.  The Gates applied at each step.
3.  The Probability Probability vector at the end of execution.

*(Note: Ensure your environment supports UI operations to see these windows).*

---

## 🤝 Contributing

Contributions are welcome! If you find a bug in the samples or want to add a new algorithm based on the principles in the book:

1.  Fork the Project.
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4.  Push to the Branch (`git push origin feature/AmazingFeature`).
5.  Open a Pull Request.

---

## 📜 Credits & License

**Author:** Johan Vos
**Publisher:** Manning Publications
**Library:** [Strange](https://github.com/gluonhq/strange)

This repository is intended for educational purposes based on the book *"Quantum Computing in Action"*.

**Disclaimer:** While these algorithms mimic quantum behavior, they are running on a **classical simulator**. Performance gains (like those in Shor's or Grover's algorithms) are theoretical until run on actual quantum hardware (which Strange can bridge to via Cloud providers).

---

*Happy Quantum Coding!* ⚛️
