Please refer to this guide while contributing to the project, in order to maintain a consistent and manageable codebase. Much of this guide will be similar to the Google JavaScript Style Guide, with slight differences. Adhering to these guidelines will also speed up the Pull Request process, as it will allow code reviewers to focus on code logic and accuracy instead of convention and style. Thank you!

## Table of Contents 
1. [**Introduction**](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#1-introduction) \
  a. [Terminology notes](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#terminology-notes) \
  b. [Guide notes](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#guide-notes)
2. [**Source File Basics**](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#2-source-file-basics) \
  a. [File Name](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#file-name)
3. [**Source File Structure**](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#3-source-file-structure) \
  a. [License or Copyright Information](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#license-or-copyright-information) \
  b. [Exports](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#exports) \
  c. [File Implementation](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#file-implementation)
4. [**Formatting**](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#4-formatting) \
  a. [Braces](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#braces) \
  b. [Block Indentation](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#block-indentation) \
  c. [Statements](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#statements) \
  d. [Column Limit](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#column-limit) \
  e. [Line Wrapping](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#line-wrapping) \
  f. [Whitespace](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#whitespace) \
  g. [Grouping Parentheses](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#grouping-parenthesis) \
  h. [Comments](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#comments)
5. [**Language Features**](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#5-language-features) \
  a. [Variable Declaration](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#variable-declaration) \
  b. [Array Literals](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#array-literals) \
  c. [Object Literals](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#object-literals) \
  d. [Classes](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#classes) \
  e. [Functions](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#functions) \
  f. [String Literals](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#string-literals) \
  g. [Number Literals](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#number-literals) \
  h. [Control Structures](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#control-structures) \
  i. [this](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#this) \
  j. [Equality Checks](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#equality-checks) \
  k. [Disallowed Features](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#disallowed-features)
6. [**Naming**](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#6-naming) \
  a. [Common Rules](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#common-rules) \
  b. [By Identifier Type](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#by-identifier-type) \
  c. [Camel Case](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#camel-case)
7. [**Documentation**](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#7-documentation) \
  a. [Commenting](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#commenting) \
  b. [JSDoc](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#jsdoc) \
  c. [Wiki Pages](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#wiki-pages)
8. [**Policies**](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#8-policies) \
  a. [Unspecified Issues](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#unspecified-issues) \
  b. [Compiler Warnings](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#compiler-warnings) \
  c. [Deprecation](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#deprecation) \
  d. [Other Coding Languages](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#other-coding-languages) \
  e. [Local Style Rules](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#local-style-rules) \
  f. [Generated Code](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#generated-code)
9. [**Appendices**](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#9-appendices) \
  a. [Commonly Misunderstood Rules](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#commonly-misunderstood-rules) \
  b. [Style Related Tools](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#style-related-tools) \
  c. [Exceptions](https://github.com/gaskij/rpicampusmap/wiki/RPI-CampusMap-Style-Guide#exceptions)

## 1. Introduction
### Terminology
### Guide Notes

## 2. Source File Basics
### File Name

## 3. Source File Structure
### License or Copyright Information
### Exports 
### File Implementation

## 4. Formatting
### Braces
### Block Indentation
### Statements
### Column Limit
### Line Wrapping
### Whitespace
### Grouping Parentheses
### Comments

## 5. Language Features
### Variable Declaration
### Array Literals
### Object Literals
### Classes
### Functions
### String Literals
### Number Literals
### Control Structures
### this
### Equality Checks
### Disallowed Features

## 6. Naming
### Common Rules
### By Identifier Type
### Camel Case

## 7. Documentation
### Commenting
### JSDocs
### Wiki Pages

## 8. Policies
### Unspecified Issues
### Compiler Warnings
### Deprecation
### Other Languages
### Local Style Rules
### Generated Code

## 9. Appendices
### Commonly Misunderstood Rules
### Style Related Tools
### Exceptions