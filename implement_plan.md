# Report UI App — Implementation Plan & Development Requirements

## 1. Project Objective

Develop a Report UI Application as a static web page for presenting research processes, experimental results, and findings based on the provided research paper (PDF), source data, and experimental outputs.

The primary objective is to transform a traditional research report into an Interactive Visual Report that allows users to understand the research methodology, workflow, and results through data visualization, dashboards, and interactive components while minimizing text-heavy content.

## 2. Project Structure

The final deliverable must contain only the following two components:

```
ReportUI/
├── index.html
└── Images/
```

- `index.html` — The main static web page containing all HTML, JavaScript, Tailwind CSS CDN references, and data required for displaying the report.
- `Images/` — A directory containing all images, figures, diagrams, and visual assets required by the application.

### Technical Requirements

- Do not implement a backend or database.
- Do not create separate CSS, JavaScript, or JSON files.
- Embed all required JavaScript and report data directly within index.html.
- Use CDN-based external libraries where necessary.
- Do not require dependency installation or a build process.
- Ensure the application can be opened directly in a web browser with an internet connection for CDN resources.
- Ensure compatibility with static web hosting services, such as GitHub Pages.
- Use relative paths for all local assets.
- Do not reference absolute paths or local development directories.

## 3. UI/UX Design Requirements

### 3.1 Design System

Use Tailwind CSS via CDN as the primary UI development framework.

The visual design must follow these principles:

- Grayscale color palette.
- Light mode only.
- Minimalist design.
- Academic and professional appearance.
- Clean dashboard layout.
- Consistent typography.
- Consistent spacing and alignment.
- Responsive layout.
- Clear visual hierarchy.
- High readability.

White, gray, and black must be the primary UI colors. Additional colors may be used exclusively for data visualization when necessary to distinguish categories, variables, or statistical information.

### 3.2 CSS Implementation

- Use Tailwind CSS utility classes as the primary styling method.
- Minimize custom CSS as much as possible.
- Avoid creating unnecessary custom design systems.
- Use custom CSS only when the required functionality cannot be reasonably achieved using Tailwind CSS.
- Maintain consistent component styling throughout the application.
- Avoid redundant styling and unnecessary visual decorations.

### 3.3 UI Components

Select appropriate UI components based on the research content and data requirements.

Potential components include:

- Navigation Menu
- Section Navigation
- Tabs
- Dropdown
- Accordion
- Metric Cards
- Dashboard Cards
- Interactive Charts
- Comparison Panels
- Data Tables
- Image Viewer
- Progress Indicator
- Tooltip
- Interactive Filters
- Case Study Selector

Do not introduce components that have no functional purpose or do not improve the user's understanding of the research.

## 4. Development Stages

### Stage 01 — Research Document and Data Analysis

Review and analyze all materials provided by the user before starting application development.

**Tasks:**

1. Read and analyze the entire research paper (PDF).
2. Review all available source data and experimental outputs.
3. Identify the research objectives, methodology, experimental setup, and results.
4. Identify the number of experiments, scenarios, case studies, and evaluation metrics.
5. Verify the relationship between raw data and the results reported in the research paper.
6. Identify available images, figures, tables, and charts.
7. Verify the completeness, consistency, and accuracy of the available information.

**Expected Outputs:**

- Research Content Structure
- Available Data Inventory
- Visualization Requirements
- Missing Information List

If any information is incomplete, inconsistent, ambiguous, or unverifiable, stop the affected task and immediately request clarification from the user.

### Stage 02 — Report Structure and Information Architecture

Develop the report structure based primarily on the content and organization of the provided research paper.

Potential report sections include:

- Research Overview
- Research Objectives
- Research Methodology
- Research Workflow
- Experimental Setup
- Results and Performance
- Comparative Analysis
- Raw Result Samples
- Discussion
- Conclusion

The sections listed above are suggestions rather than mandatory sections for every research project.

**Requirements:**

- All report sections must correspond to the actual research content.
- Do not introduce experimental sections that do not exist in the research.
- Do not introduce additional analytical results without supporting data.
- Minimize unnecessary descriptive text.
- Organize the content into a logical sequence from input and methodology to output and findings.
- Prioritize information that contributes directly to understanding the research.

### Stage 03 — Research Workflow Visualization

Develop a visual workflow or workflow mockup to communicate the direction, sequence, and relationships between research stages.

**Requirements:**

- Clearly illustrate the sequence of research stages.
- Identify the input, process, and output of each stage using verified information.
- Illustrate relationships between research processes.
- Use diagrams, icons, cards, arrows, and connectors where appropriate.
- Consider interactive workflow components that allow users to explore individual stages.
- Maintain consistency between the workflow and the actual research methodology.

The workflow must represent the methodology described in the research paper. Do not introduce additional processes, algorithms, or research stages without supporting evidence.

### Stage 04 — Dashboard and Data Visualization

Develop the experimental results section with an emphasis on dashboards, charts, and visual representations rather than extensive textual descriptions.

Select appropriate visualization methods based on the characteristics of the available data.

| Visualization Type | Intended Application |
|---|---|
| Metric Cards | Key Performance Indicators |
| Bar Chart | Performance Comparison |
| Line Chart | Trends and Progression |
| Scatter Plot | Relationship Analysis |
| Box Plot | Statistical Distribution |
| Histogram | Frequency Distribution |
| Heatmap | Spatial or Numerical Distribution |
| Radar Chart | Multi-metric Comparison |
| Confusion Matrix | Classification Performance |
| Comparison Table | Detailed Numerical Comparison |
| Image Comparison | Visual Result Evaluation |

External JavaScript visualization libraries may be used through CDN, including:

- Chart.js
- Apache ECharts
- Plotly.js

Select libraries according to the actual visualization requirements and avoid unnecessary dependencies.

**Requirements:**

- Select chart types according to the characteristics of the actual data.
- Do not use every visualization type unnecessarily.
- Avoid redundant visualizations.
- Clearly display metric names, measurement units, legends, and axis labels.
- Provide interactive tooltips where appropriate.
- Implement interactive filtering when supported by the available data.
- Ensure that all statistical values are extracted or calculated from verified source data.
- Do not generate estimated or fabricated values to complete a dashboard.
- Maintain consistent scales when comparing experimental results.
- Prioritize meaningful visual communication over decorative graphics.

### Stage 05 — Interactive Demonstration and Animation

Introduce lightweight interactive components and animations to improve the communication of research processes and experimental results.

An example interaction sequence is:

**Before → Working → Result**

- **Before:** Display the initial input or condition before processing.
- **Working:** Demonstrate the research process, computational procedure, or intermediate stage.
- **Result:** Display the final output or experimental result.

Potential interactive features include:

- Step-by-step Demonstration
- Before/After Comparison Slider
- Interactive Image Switching
- Play/Pause Animation
- Process Timeline
- Interactive Workflow
- Result Comparison Toggle
- Parameter Selection
- Case Study Selector
- Interactive Chart Filtering

**Requirements:**

- Animations must contribute to the understanding of the research rather than serve only as decoration.
- Use verified experimental data and actual research images.
- Do not create animations that misleadingly represent fabricated simulation results.
- If an animation is intended only to explain a concept or process, clearly label it as an Illustrative Demonstration.
- Avoid excessive animation that negatively affects usability or application performance.
- Ensure that interactive components remain functional within a static web environment.

### Stage 06 — Raw Result Sampling

Minimize case-by-case reporting to prevent excessive information and unnecessarily long report pages.

Apply the following conditions:

- If the total number of cases is 20 or fewer, individual cases may be displayed according to their relevance and presentation requirements.
- If the total number of cases exceeds 20, select only 5 representative cases for displaying raw experimental results.

**Sampling Requirements:**

- Select samples exclusively from actual experimental data.
- Clearly define the sampling criteria.
- Select samples that represent the characteristics and diversity of the experimental results.
- Do not select only the best-performing cases.
- Avoid cherry-picking results that could introduce misleading interpretations.
- Display Case IDs or other identifiers that allow the selected samples to be traced back to their original experimental records.
- If an appropriate sampling strategy cannot be determined, request clarification from the user before proceeding.

**Important:**

The sampling limitation applies exclusively to the presentation of individual raw results.

All statistical summaries, performance metrics, aggregate calculations, and comparative charts must be calculated using the complete relevant dataset, not only the five selected samples.

### Stage 07 — Image and Asset Management

Collect, organize, and manage all visual assets required for the report.

**Tasks:**

1. Extract relevant figures and images from the research paper.
2. Collect images from actual experimental outputs.
3. Store all required visual assets within the Images/ directory.
4. Apply clear and consistent file naming conventions.
5. Verify image quality, resolution, and readability.
6. Optimize image file sizes without compromising important research information.
7. Remove unused visual assets.
8. Verify that all image references use relative paths and correct filename capitalization.

**Requirements:**

- Do not fabricate experimental images.
- Do not use AI-generated images as substitutes for actual experimental results.
- Do not modify images in ways that alter the interpretation of research findings.
- Preserve the original meaning and accuracy of research figures.
- Clearly distinguish illustrative graphics from actual experimental outputs.

### Stage 08 — Integration and Quality Assurance

Integrate all report sections, UI components, dashboards, visualizations, workflows, and interactive features into a single index.html file.

Conduct functional and research accuracy verification before final delivery.

**Functional Checklist:**

- [ ] index.html can be opened directly in a web browser.
- [ ] Tailwind CSS CDN loads correctly.
- [ ] All required external libraries load correctly.
- [ ] All images and visual assets display correctly.
- [ ] No broken links or missing assets.
- [ ] Navigation components function correctly.
- [ ] Interactive components function correctly.
- [ ] Charts and dashboards display correctly.
- [ ] No JavaScript runtime errors.
- [ ] No dependencies on local development directories.
- [ ] Responsive layout supports desktop, tablet, and mobile devices.
- [ ] Application is compatible with static web hosting.
- [ ] Relative paths and filename capitalization are correct.

**Research Accuracy Checklist:**

- [ ] Report sections correspond to the research paper.
- [ ] Research workflow corresponds to the actual methodology.
- [ ] Number of cases and experiments is accurate.
- [ ] Evaluation metrics and measurement units are accurate.
- [ ] Statistical calculations use the complete relevant dataset.
- [ ] All experimental results are traceable to their original sources.
- [ ] No fabricated data or placeholder results.
- [ ] No unsupported interpretations or conclusions.
- [ ] Selected samples do not misrepresent the overall experimental results.
- [ ] Illustrative demonstrations are clearly distinguished from actual research outputs.

### Stage 09 — Final Packaging and Delivery

After completing development and quality assurance, package the application into a ZIP archive.

The final archive must follow this exact structure:

```
ReportUI.zip
├── index.html
└── Images/
    └── [Required Visual Assets]
```

The ZIP archive must contain only index.html and the Images/ directory at its root level.

Do not include:

- Development files
- Temporary files
- Separate CSS files
- Separate JavaScript files
- Separate JSON files
- Dependency directories
- Build configuration files
- Original research papers
- Unused images
- Raw source datasets
- Unnecessary documentation
- System-generated hidden files

The final application must be ready for immediate use after extracting the ZIP archive.

## 5. Strict Data Integrity Rules

The following rules are mandatory and take priority over all design and development requirements.

### Rule 01 — No Fake Data

Never generate fabricated data, experimental results, statistical values, or performance metrics.

### Rule 02 — No Unsupported Assumptions

Never make assumptions about research data, experimental conditions, methodology, or results without verification or user approval.

### Rule 03 — No Fabricated Results

Never create artificial results to fill missing information or make the report appear complete.

### Rule 04 — No Unauthorized Modification

Never modify original research data or alter the meaning of experimental findings without explicit authorization.

### Rule 05 — Source Traceability

All reported information, statistics, and experimental results must be traceable to the provided research paper or verified source data.

### Rule 06 — No Silent Data Substitution

Never replace missing information with external data, estimated values, or unrelated experimental results without explicit user approval.

### Rule 07 — Ask Before Proceeding

Immediately request clarification from the user whenever uncertainty exists regarding:

- Research information
- Number of experiments
- Number of cases
- Report section requirements
- Research methodology
- Evaluation metrics
- Statistical calculations
- Measurement units
- Sampling criteria
- Missing experimental results
- Conflicting information
- Visualization requirements
- Interpretation of research findings

Do not independently resolve uncertainties that may affect research accuracy.

### Rule 08 — Accuracy Over Visual Completeness

Research accuracy must always take priority over visual appearance, dashboard completeness, and presentation quality.

If verified information is unavailable, request clarification instead of generating placeholder or fabricated results.

## 6. AI Agent Execution Protocol

The AI agent must follow the execution sequence below.

### Phase A — Analysis and Planning

1. Review the provided research paper and all available source data.
2. Summarize the understanding of the research.
3. Identify the available experimental results and visual assets.
4. Propose the report structure.
5. Propose the research workflow visualization.
6. Propose appropriate dashboards, charts, and interactive components.
7. Identify missing information, uncertainties, and potential inconsistencies.
8. Request user confirmation before proceeding with implementation.

### Phase B — Implementation

1. Establish the required project structure.
2. Develop the Tailwind CSS-based UI.
3. Implement the approved report sections.
4. Develop research workflow visualizations.
5. Implement dashboards and charts using verified data.
6. Implement interactive demonstrations and animations.
7. Select representative raw result samples.
8. Organize all visual assets.
9. Integrate all components into index.html.

### Phase C — Verification and Delivery

1. Verify research accuracy.
2. Verify statistical calculations.
3. Verify data traceability.
4. Test all interactive components.
5. Test responsive layouts.
6. Test direct browser execution.
7. Verify compatibility with static web hosting.
8. Remove unnecessary files.
9. Package the final application into ReportUI.zip.
10. Deliver the completed ZIP archive to the user.

If uncertainty arises during any phase, stop the affected task and request clarification before continuing.

The AI agent must not make independent decisions that could affect the scientific accuracy or interpretation of the research.

## 7. Definition of Done

The project is considered complete only when all of the following conditions are satisfied:

- The application accurately presents the research methodology and experimental results.
- The report follows the content of the provided research paper.
- The UI follows a grayscale, minimalist, and professional design system.
- Tailwind CSS via CDN is used as the primary styling framework.
- Research results are primarily communicated through dashboards, charts, and interactive visualizations.
- Research workflows are clearly illustrated.
- Interactive demonstrations are functional and meaningful.
- Excessive text and case-by-case reporting are minimized.
- All data and experimental results are verified and traceable.
- No fabricated data or unsupported research findings are included.
- The application functions without a backend, database, or build process.
- The application is compatible with static web hosting.
- The final ZIP archive contains only index.html and Images/.

## 8. Final Deliverable

**File Name:** ReportUI.zip

**Application Type:** Static Web Application

**UI Framework:** Tailwind CSS via CDN

**Design Theme:** Grayscale / Light Mode

**Presentation Approach:** Interactive Visual Research Report

**Data Policy:** Verified Research Data Only

**Final Directory Structure:**

```
ReportUI.zip
├── index.html
└── Images/
```

The final deliverable must be fully functional, visually consistent, scientifically accurate, and ready for deployment without additional configuration.
