# ESM File Format Research Document

This document serves as a comprehensive guide on the ESM file format used across various Elder Scrolls games, particularly Morrowind, Oblivion, and Skyrim. 

## Table of Contents
1. [Introduction](#introduction)
2. [Binary Structure](#binary-structure)
3. [Header Specifications](#header-specifications)
4. [Record Types](#record-types)
5. [Format Comparisons](#format-comparisons)
6. [References](#references)

## Introduction
The ESM (Elder Scrolls Master) file format has been pivotal in defining how data is structured in The Elder Scrolls series. Understanding its structure is crucial for modding and game development.

## Binary Structure
The binary structure of ESM files is critical for understanding how information is organized and accessed in these files. 

- **Byte Order**: ESM files typically use little-endian byte order.
- **Padding**: Specific areas might include padding bytes to maintain alignment.

An example of the basic structure can be illustrated as follows:
- **File Size**: Total size of the file.
- **Magic Number**: Identifier for ESM files.
- **Versioning**: Versioning information for the specific ESM format.

## Header Specifications
The header of an ESM file provides essential metadata about the file's contents.

- **Magic Number**: The first bytes of the file, usually "ESM".
- **Version**: Indicates the file version (e.g., 1.0, 2.0).
- **Data Size**: Total amount of relevant data contained in the file.

## Record Types
ESM files are composed of various record types that denote different data entities within the game:

- **GRUP** (Group Records): Organize records into groups for easier access.
- **Record Headers**: Each record has a defined header indicating its type and size.
- **Data Records**: Actual game data, such as Npcs, Items, Quests, etc.

## Format Comparisons
### Morrowind vs. Oblivion vs. Skyrim
- **Morrowind**: Utilizes a simpler structure with less complex record dependencies.
- **Oblivion**: Introduced changes in how references are managed and how data is structured within records.
- **Skyrim**: Further evolved the format with an emphasis on performance and complexity, allowing richer data structures.

### Key Differences:
| Feature             | Morrowind                 | Oblivion                   | Skyrim                  |
|---------------------|---------------------------|---------------------------|-------------------------|
| Record Size         | Smaller                    | Medium                    | Larger                  |
| Grouping            | Basic groupings           | More complex groupings    | Advanced groupings      |
| Complexity          | Linear relationships       | Nested relationships       | Graph-like relationships |

## References
- [FOPDOC](link_to_fopdoc)
- [esplugin](link_to_esplugin)
- [UESP Wiki](https://en.uesp.net/wiki/Main_Page)
- Other authoritative sources regarding ESM structures.

---

This document aims to provide a thorough understanding of the ESM file formats, serving as a valuable reference for developers and modders alike. Further details can be expanded as more research is conducted and more sources are analyzed.  

Date of last update: 2026-03-26 02:00:41