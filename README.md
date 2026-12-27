<div align="center">

# CS61B

### UC Berkeley CS61B — Spring 2024 coursework

**Java implementations, labs, discussions, homework, and projects**

[Course Website](https://sp24.datastructur.es/) · [Project 3 Guide](proj3/README.md) · [Project 2 Data](https://drive.google.com/file/d/1xGTZqCo5maiZjA307OPocmKDOTYlJXnz/view?usp=sharing)

</div>

---

## About this repository

> These are the Solutions of UC Berkeley CS61B Spring 2024, (the unlocked projects and labs from it, thx to Josh Hug <3)
> with some discussions solved (the others are solved on papers so I didn't upload it, anyways, you will find all solutions and discussions and course materials for free on it's website)

This repository is a personal collection of completed coursework from CS61B: Data Structures. It contains Java source code and tests for selected assignments, labs, discussions, homework, and projects.

> [!NOTE]
> This repository is shared for learning and reference. If you are currently taking the course, follow your institution's academic-integrity policy and attempt assignments independently before consulting solutions.

---

## Contents

- [Repository map](#repository-map)
- [Quick start](#quick-start)
- [Open and run in IntelliJ](#open-and-run-in-intellij)
- [Running individual assignments](#running-individual-assignments)
- [Project 2A and 2B data](#project-2a-and-2b-data)
- [Project 3: random 2D world](#project-3-random-2d-world)
- [Running tests](#running-tests)
- [Troubleshooting](#troubleshooting)
- [Original project data link](#original-project-data-link)

---

## Repository map

| Area | Assignments | Main topics |
| :--- | :--- | :--- |
| `hw0b/`, `hw2/` | Homework 0B, Homework 2 | Java exercises, collections, Percolation |
| `lab01/`–`lab10/` | Lab 01–Lab 10 | Arithmetic, lists, bombs, recursion, sorting, maps, trees, hash maps, tile engines, Tetris |
| `proj0/` | Project 0 | 2048 game logic and rendering |
| `proj1a/`–`proj1c/` | Projects 1A–1C | Linked and array deques, generic deques, guitar synthesis |
| `proj2a/`–`proj2c/` | Projects 2A–2C | NGrams, WordNet, graph algorithms, Hyponyms |
| `proj3/` | Project 3 | Random BSP-generated 2D world |
| `disscuss01/`, `Discuss03/` | Discussions | Discussion exercises and supporting materials |
| `library-sp24/` | Shared dependency | CS61B course library used across modules |
| `lectureCode-sp23/` | Lecture examples | Supporting lecture code |

---

## Quick start

### Prerequisites

- **Java 17 or newer** is recommended.
- **IntelliJ IDEA** is the simplest supported environment because the repository includes `.idea` module configuration.
- Git, for cloning and updates.
- A display capable of opening the Java Swing/StdDraw applications used by the projects and labs.

Check Java with:

```bash
java -version
```

### Clone

```bash
git clone https://github.com/TheXpingu1n/CS61B.git
cd CS61B
```

Alternatively, download and extract the repository as a ZIP archive, then open the folder in IntelliJ.

---

## Open and run in IntelliJ

1. Start **IntelliJ IDEA** and choose **Open**.
2. Open the repository root, `CS61B/`.
3. When prompted, trust and load the project.
4. Use **File → Project Structure → Project** and confirm a valid JDK is selected.
5. Add `library-sp24/` to the module dependencies of the assignment you want to run.
6. Open the desired module's `src` folder.
7. Find a class containing `public static void main(String[] args)`.
8. Right-click the file and select **Run `<ClassName>.main()`**.

The repository includes one IntelliJ module for many assignments. Open only the module you need and keep the shared `library-sp24/` dependency attached to that module.

---

## Running individual assignments

### Homework

| Assignment | Entry point | What to run |
| :--- | :--- | :--- |
| `hw0b/` | `JavaExercises.java`, `MapExercises.java`, `ListExercises.java` | Exercise classes or their JUnit tests |
| `hw2/` | `Percolation.java`, `InteractivePercolationVisualizer.java` | Run the visualizer to inspect the Percolation implementation |

### Labs

| Assignment | Entry point | Notes |
| :--- | :--- | :--- |
| `lab01/` | `Arithmetic.java` | Arithmetic exercise |
| `lab02/` | `bomb.BombMain` | Bomb lab entry point |
| `lab05/` | `UnionFind.java` | Union-Find implementation |
| `lab06/` | `BSTMap.java`, `ULLMap.java` | Map implementations |
| `lab07/` | `RedBlackTree.java` | Red-Black Tree implementation |
| `lab08/` | `hashmap.MyHashMap` | Hash map implementation |
| `lab09/` | `gameoflife.BoringWorldDemo`, `gameoflife.RandomWorldDemo` | Tile-based world examples |
| `lab10/` | `tetris.Tetris` | Tetris implementation |

### Projects

| Assignment | Entry point | Purpose |
| :--- | :--- | :--- |
| `proj0/` | `game2048rendering.Main` | Run the 2048 game |
| `proj1a/` | `LinkedListDeque61B.java` | Deque implementation |
| `proj1b/` | `ArrayDeque61B.java` | Deque implementation |
| `proj1c/` | `gh2.GuitarHeroLite`, `gh2.TTFAF` | Deques and synthesized instruments |
| `proj2a/` | `main.Main` | Start the NGrams server |
| `proj2b/` | `main.Main` | Start the graph and Hyponyms server |
| `proj2c/` | `main.Main` | Start the expanded Ngordnet server |
| `proj3/` | `core.Main` | Generate and display a random world |

---

## Project 2A and 2B data

Projects 2A and 2B require external text data for WordNet, NGrams, or Hyponyms behavior.

Download the provided data archive:

**https://drive.google.com/file/d/1xGTZqCo5maiZjA307OPocmKDOTYlJXnz/view?usp=sharing**

After downloading and extracting it, place the data in the location expected by the relevant project's `src/main/Main.java`. The current implementations use project-relative paths such as `./data/wordnet/...` and `./data/ngrams/...`, so run the server from the module directory or configure the working directory accordingly in IntelliJ.

Typical project 2 server flow:

1. Download the data archive.
2. Extract it into the appropriate project directory.
3. Open `proj2a/src/main/Main.java`, `proj2b/src/main/Main.java`, or `proj2c/src/main/Main.java`.
4. Run `main`.
5. Open the address printed in the console.

---

## Project 3: random 2D world

The Project 3 implementation generates a 50 x 50 tile world using:

- A **Binary Space Partition** to divide the map into regions.
- Random room sizes and partition layouts.
- A graph-based **Dijkstra-style corridor generator** to connect all rooms.
- A seed-aware generation path for reproducible worlds.

### Run a random world

Open `proj3/src/core/Main.java`. It currently calls:

```java
World.start();
```

Run `core.Main` to generate a new random world each time.

### Run a seed-based world

Uncomment or replace the seed example in `proj3/src/core/Main.java` with:

```java
java.util.Scanner sc = new java.util.Scanner(System.in);
System.out.println("Enter the seed: ");
String str = sc.nextLine();
TETile[][] tiles = AutograderBuddy.getWorldFromInput(str);
World.DisplayOutput(tiles);
```

Seed input must use the form `n####s`, where `####` is a numeric `long` seed.

Examples:

```text
n12345s
N987654321s
```

For the full algorithm explanation and class breakdown, see [`proj3/README.md`](proj3/README.md).

---

## Running tests

Most modules include JUnit tests in a `tests/` directory. IntelliJ will usually detect these automatically when JUnit is configured.

Typical test workflow:

1. Open a test class such as `hw2/tests/PercolationTest.java`.
2. Right-click the test class or a test method.
3. Select **Run**.
4. Review failures in the IntelliJ test runner.

To keep one module independent of another, run tests while using that module's JDK and library dependencies.

---

## Troubleshooting

### Missing classes or packages

Make sure `library-sp24/` is selected as a project library and attached to the relevant module.

### IntelliJ cannot resolve imports

1. Open **File → Project Structure**.
2. Choose **Modules**.
3. Confirm the module's source roots include `src/` and `tests/`.
4. Attach the `library-sp24/` library.
5. Select a valid JDK.

### Project 2 returns file-not-found errors

Confirm that the Project 2 data files are downloaded and extracted in the expected working directory. In IntelliJ, check **Run/Debug Configurations → Working directory**.

### Graphics do not open

The GUI projects use Java desktop rendering. Run them on a desktop environment or with an IDE that supports the JVM's graphics output. Java headless environments may not be able to display Swing or StdDraw windows.

### Incorrect Project 3 output for a seed

Use the seed format `n<long-seed>s` and pass the generated grid to `World.DisplayOutput(...)`. The random path and seed path intentionally use separate generation methods.

---

## Original project data link

For data to test Project 2A and Project 2B:

https://drive.google.com/file/d/1xGTZqCo5maiZjA307OPocmKDOTYlJXnz/view?usp=sharing

