# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains faculty evaluation data and analysis reports for the Department of Electronics and Communications Engineering Technology - Department of Civil and Petroleum Engineering Technology (DECET-DCPET) at Polytechnic University of the Philippines.

## Repository Structure

The repository contains three main evaluation documents:

- `Faculty Evaluation DCPET-DECET Overall.md` - Comprehensive evaluation summary with performance trends and analysis across multiple academic years (2223-2425)
- `Faculty Evaluation DCPET-DECET 2324 2nd Sem comment.md` - Large dataset containing detailed evaluation scores and comments (1.1MB file)
- `Faculty Evaluation Data Analysis Template.md` - Template document with data analysis framework, charts, and visualization templates using Mermaid diagrams

## Data Structure

### Evaluation Categories
The evaluation system uses 7 categories:
1. Category 1: Instruction
2. Category 2: Commitment  
3. Category 3: Independent Learning
4. Category 4: Materials
5. Category 5: Climate
6. Category 6: Organization
7. Category 7: Assessments

### Rating Scale
- **Outstanding (O):** 91.0 to 100.0
- **Very Satisfactory (VS):** 71.0 to 90.9999
- **Satisfactory (S):** 51.0 to 70.9999
- **Fair (F):** 31.0 to 50.9999
- **Poor (P):** 20.0 to 30.9999

## Working with Large Files

The comment data file (`Faculty Evaluation DCPET-DECET 2324 2nd Sem comment.md`) is 1.1MB and requires special handling:
- Use `offset` and `limit` parameters when reading specific portions
- Use Grep tool to search for specific content within the file
- File contains detailed evaluation data across multiple semesters with faculty names, scores, and student comment counts

## Data Analysis Features

The template document includes:
- Mermaid diagram templates for data visualization
- Performance trend analysis frameworks
- Risk assessment matrices
- Category-specific performance breakdowns
- Student engagement metrics
- Intervention recommendation frameworks

## Common Tasks

### Analyzing Faculty Performance
- Search for specific faculty members using Grep tool
- Extract performance trends across semesters
- Compare category scores for individual faculty
- Identify improvement or declining patterns

### Data Visualization
- Modify existing Mermaid charts in the template
- Create new performance visualizations
- Generate comparative analysis charts
- Update trend analysis graphs

### Report Generation
- Extract summary statistics from the large dataset
- Create focused reports for specific time periods
- Generate faculty-specific performance summaries
- Compile department-wide insights

## File Handling Best Practices

- Always check file sizes before reading entire contents
- Use targeted searches rather than full file reads for the comment data
- Preserve existing data structure when making modifications
- Maintain consistent formatting for tabular data
- Back up original data before making significant changes