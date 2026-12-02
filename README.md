# Business Analytics Career & Curriculum Intelligence

An interactive data storytelling application evaluating how the University of Cincinnati's Business Analytics curriculum aligns with technical skill requirements, workforce demand, and emerging career opportunities.

## Overview

Do our analytics courses teach what employers ask for?

As Business Analytics students preparing to enter the workforce, we wanted to understand how our academic experience aligns with industry expectations. We developed an interactive web application combining occupational skill requirements, employment projections, historical hiring trends, and curriculum analysis to identify strengths and opportunities within our degree program.

The project translates complex labor market data into an accessible, evidence-based narrative for students, educators, and employers.

## Project Scope

| Metric | Coverage |
|---|---:|
| Occupations analyzed for technology prevalence | 190 |
| Occupations in career alignment visualization | 85 |
| Technical and professional competencies | 20 |
| University courses evaluated | 13 |
| Course-to-competency mappings | 40 |
| Employment sectors | 8 + national benchmark |
| Hiring data period | February 2020–November 2026 |

## Data Sources

- **O*NET:** Occupational skills, knowledge, and technology requirements.
- **U.S. Bureau of Labor Statistics (BLS):** Employment projections, annual job openings, and median wages.
- **Indeed Hiring Lab:** Historical job posting indices through November 13, 2026.
- **University of Cincinnati:** Business Analytics and mathematics course-to-competency mapping.

## Application Features

### 1. Interactive Curriculum Coverage Assessment

Users begin by estimating how much occupational technology demand is addressed by the curriculum before revealing the calculated coverage distribution.

Coverage is weighted by the prevalence of each measurable technology across selected occupations.

### 2. Historical Hiring Trends

An interactive time-series visualization compares Data & Analytics hiring activity with eight other series, including the national benchmark.

Job posting activity is expressed using a base-100 index referenced to February 2020, enabling comparisons across sectors with different absolute posting volumes.

Users can select sectors and explore historical values through interactive tooltips.

### 3. Technical Competency Analysis

A dynamic, filterable bar chart compares occupational technology prevalence with curriculum coverage across business and finance, computing, management, and other selected occupations.

Competencies are classified as:

- **Full:** Substantially covered within the curriculum.
- **Partial:** Addressed but not comprehensively covered.
- **None:** No coverage identified in the assessed curriculum.

Users can select individual competencies to identify associated courses.

### 4. Course-to-Competency Matrix

An interactive matrix visualizes how technical and professional competencies are distributed across 13 courses.

Primary and supporting instructional relationships are distinguished through marker sizes, while color indicators communicate overall curriculum coverage.

This visualization helps identify curriculum gaps and concentrations of technical instruction.

### 5. Career Opportunity Quadrant

A bubble chart evaluates 85 occupations across business, finance, computing, and management using:

- **X-axis:** Curriculum alignment.
- **Y-axis:** Projected employment growth.
- **Bubble size:** Annual job openings.
- **Color:** Occupational family.

Fixed reference thresholds of 25% curriculum alignment and 5% projected employment growth divide occupations into four analytical quadrants.

Interactive tooltips provide occupation-specific growth, compensation, openings, and alignment metrics.

### 6. Curriculum Recommendations

The application synthesizes analytical findings into potential curriculum improvements, emphasizing competencies with substantial occupational prevalence and limited academic coverage.

## Key Findings

### Curriculum Coverage

Approximately **49%** of measured, prevalence-weighted technology requirements are fully covered by the assessed curriculum.

- Fully covered: 49.4%
- Partially covered: 26.6%
- No identified coverage: 24.0%

### Hiring Trends

By November 2026, Data & Analytics job postings were approximately **38% below** their February 2020 benchmark, while overall U.S. postings were approximately 5% above their benchmark.

### Technical Competency Gaps

Several widely represented technologies have no identified curriculum coverage:

| Competency | Occupational prevalence |
|---|---:|
| ERP and CRM systems | 79% |
| Cloud computing | 35% |
| Git and version control | 23% |
| Big data and distributed computing | 20% |

Within computing occupations specifically, both cloud computing and version control appear in approximately 78% of occupational technology profiles.

### Career Alignment

Under the project's original alignment methodology, 28 of the 45 occupations with projected employment growth of at least 5% fall below the 25% curriculum alignment threshold.

These findings suggest opportunities to strengthen technical instruction while maintaining the program's existing analytical and quantitative foundations.

## Technical Implementation

The final application is implemented as a standalone, client-side web experience.

- **HTML5:** Semantic page structure and interactive storytelling.
- **CSS3:** Responsive layouts, visual styling, and dark mode support.
- **JavaScript:** Data processing, filtering, dynamic calculations, and user interactions.
- **SVG:** Custom-rendered interactive data visualizations.
- **JSON:** Embedded analytical datasets.

The application requires no backend, database connection, or external visualization framework.

## Running the Application

Open `UC_BANA_CareerAnalysisViz-1.html` in a modern web browser.

All analytical data and visualization logic are embedded directly within the HTML file. An internet connection is optional for loading external fonts.

## Analytical Limitations

- Curriculum coverage reflects assessed academic exposure rather than demonstrated professional proficiency.
- Occupational technology prevalence should not be interpreted as the percentage of current job advertisements requesting a skill.
- Six competencies lack comparable occupational technology prevalence measurements and are excluded from demand-weighted coverage calculations.
- Sector-level hiring indices measure relative changes in posting activity, not absolute employment demand.
- The career opportunity quadrant uses alignment scores calculated from the original curriculum mapping. These scores require recalculation to reflect subsequent mapping revisions.
- Curriculum classifications and quadrant thresholds represent analytical assumptions rather than official university standards.

## Future Development

- Recalculate occupational alignment scores using the revised curriculum mapping.
- Automate data ingestion and transformation.
- Incorporate more granular job posting and skill demand data.
- Validate competency classifications with faculty and industry professionals.
- Extend the analysis to elective selection and individualized career preparation.

## Contributors

- Clara Mouchenier
- Collin Anderson
- Isabella Lambrinides
- Marissa Le

Developed as a collaborative academic project at the University of Cincinnati's Carl H. Lindner College of Business.

This project represents independent student research and is not an official university curriculum assessment.
