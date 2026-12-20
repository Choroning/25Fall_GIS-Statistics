# [Fall 2025] Global Information Society and Creative Functions of Statistics

![Last Commit](https://img.shields.io/github/last-commit/Choroning/25Fall_GIS-Statistics)
![Languages](https://img.shields.io/github/languages/top/Choroning/25Fall_GIS-Statistics)

This repository archives lecture notes and coursework for the Global Information Society and Creative Functions of Statistics course.

*Author: Cheolwon Park (Korea University Sejong, CSE) - Year 2 (Sophomore) as of 2025*
<br><br>

## 📑 Table of Contents

- [About This Repository](#about-this-repository)
- [Course Information](#course-information)
- [Prerequisites](#prerequisites)
- [Repository Structure](#repository-structure)
- [License](#license)

---


<br><a name="about-this-repository"></a>
## 📝 About This Repository

- `Lecture-Notes/` holds lecture notes that follow the textbook chapter numbers (`Ch01`-`Ch06`); the topics taught with lecture slides and assignment materials outside the textbook are in lecture units beyond the textbook (`Ch09`-`Ch13`), and the foundations of statistical inference and the topic of spatial autocorrelation and spatial regression, which the course did not cover, are in the supplementary units `Ch14` and `Ch15`, respectively.
- `Coursework/` holds the chapter R lab code (`Lab##`) and the handout, explanations, and code of Report 2 (`HW02`), with sample datasets in each item's `data/`.
- Every lecture note comes as an English (`.md`) and Korean (`.ko.md`) pair.
- The R code files carry **Doxygen-style headers**.

> **🤖 Use of Generative AI Tools**
> This course restricts the use of generative AI tools; this repository uses [Claude Code](https://claude.ai/download) for documentation.

<br><a name="course-information"></a>
## 📚 Course Information

- **Semester:** Fall 2025 (September - December)
- **Affiliation:** Korea University Sejong

| Course&nbsp;Code| Course            | Type          | Instructor      | Organized&nbsp;by                       |
|:----------:|:------------------|:-------------:|:---------------:|:----------------------------------------|
|`GSQR026-00`|GLOBAL INFORMATION SOCIETY AND CREATIVE FUNCTIONS OF STATISTICS|Core Liberal Arts|Prof. Heeyoung&nbsp;Kim|Institute for General Education, Sejong|

### Course Overview

A core general studies course for students new to statistics, in which students summarize data, draw graphs, and learn statistical analysis with R. The instructors, schedule, assessment, course policies, and progress are in the [course information document](Course-Information.md).

<br><a name="prerequisites"></a>
## ✅ Prerequisites

- Basic understanding of statistics concepts
- R interpreter installed
- Familiarity with command-line tools or an IDE

- **💻 Development Environment**

| Tool | Company |  OS  | Notes |
|:-----|:-------:|:----:|:------|
|RStudio|Posit PBC|macOS|Most used IDE|
|Visual Studio Code|Microsoft|macOS|With the R extension|

<br><a name="repository-structure"></a>
## 🗂 Repository Structure

```plaintext
25Fall_GIS-Statistics
├── Lecture-Notes               Lecture notes by chapter
├── Coursework                  Lab R code by chapter and Report 2
├── images                      Figures of the lecture notes and assignment explanations
├── Course-Information.ko.md    Course operations
├── Course-Information.md
├── LICENSE                     Documentation license (CC BY-NC-SA 4.0)
├── LICENSE-CODE                Code license (PolyForm Noncommercial 1.0.0)
├── README.ko.md
└── README.md
```

The CSV and TXT files for the data import exercises (`data_ex.csv`, `data_ex-1.txt`, `data_ex-2.txt`, `data_ex_col.txt`) are in `Coursework/Lab04_Data-Import-and-Export/data/`, and the US Census Bureau state boundary shapefile (`cb_2024_us_state_5m.*`) and the CSV of literacy rates by state (`us_literacy_rates_by_state_2025.csv`) are in `Coursework/HW02_Advanced-Visualization/data/`. The map code in `Lab10` reads the data in `HW02`.

The units are listed in the [`Lecture-Notes` index](Lecture-Notes/README.md), and the lab code and assignment documents in the [`Coursework` index](Coursework/README.md).

<br><a name="license"></a>
## 🤝 License

The documents in this repository (lecture notes, explanations, and summary sheets) are licensed under [CC BY-NC-SA 4.0](LICENSE), and the code under [PolyForm Noncommercial 1.0.0](LICENSE-CODE). Figures and example code taken from lecture slides and textbooks, as well as assignment handouts and template code distributed by the course, belong to their original authors and are not covered by these licenses.

---
