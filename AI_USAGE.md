# AI Usage Documentation

## 1. AI Tools Used

During this project, I used ChatGPT as a supporting tool for programming, statistical analysis, troubleshooting, and scientific documentation.

## 2. Scope of AI Assistance

I developed the project progressively according to the assignment requirements, testing each section and documenting my progress through Git commits.

I used ChatGPT for:

- Clarifying technical and statistical concepts.
- Exploring implementation alternatives and refining Python code.
- Identifying and resolving programming errors.
- Reviewing statistical results and validation methods.
- Translating code comments and refining scientific explanations in English.

## 3. Examples of AI Assistance

Technical assistance included implementing exponential sampling, extracting storage types from textual descriptions, and developing statistical calculations.

I also used ChatGPT to translate and refine code comments, improve scientific terminology, and ensure that the written explanations were clear and consistent with the results.

## 4. Verification of Results

I verified the implementation through code execution, numerical comparisons, visual inspection, and assertion-based checks.

For Q1, I examined spike timing, inter-spike intervals, reproducibility, edge cases, and agreement with theoretical expectations.

For Q2, I checked data quality, category mappings, histogram counts, outlier identification, and the consistency of statistical results before and after filtering potential outliers.

## 5. Critical Evaluation of AI Suggestions

### Outlier Visualization

The initial visualization did not clearly represent the distribution of extreme laptop prices. I examined several alternatives and selected two histograms with equal bin widths and separate axis scales to improve clarity while maintaining consistency.

I verified that the histogram counts matched the corresponding datasets.

### Spearman Correlation

The initial Spearman correlation calculation required SciPy, which was not installed in my working environment.

After exploring an alternative with ChatGPT, I used Pearson correlation between ranked values. This preserved the mathematical definition of Spearman correlation without introducing an additional dependency.

Throughout the project, I reviewed the implementation and results and took responsibility for the final analytical decisions and scientific conclusions.