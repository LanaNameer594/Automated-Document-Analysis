# Automated Document Analysis & Text Mining Pipeline

### Python-Based Information Extraction and Computational Linguistics

An independently developed Python document processing and rule-based text mining pipeline designed to automate the extraction, organization, and analysis of linguistic patterns across historical government documents.

The project combines PDF text extraction, optical character recognition (OCR), regular expressions, keyword-in-context (KWIC) extraction, collocation analysis, and automated structured reporting to support corpus-assisted academic research.

Developed independently at the American University of Sharjah (AUS), Fall 2025.

## Project Overview

Analyzing large collections of historical documents presents challenges involving inconsistent document formats, scanned pages, repetitive manual text extraction, and the identification of recurring linguistic patterns.

This project was developed to address these challenges through an automated Python-based document processing workflow.

The pipeline was originally created to support an independent academic research paper titled *The Language of Liberation: U.S. Discourse, Iraqi Women, and the Postcolonial Politics of Empowerment.*

Although the associated course focused exclusively on academic writing, I independently developed a computational methodology to support systematic document analysis and evidence-based qualitative interpretation.

The implementation bridges computer science, computational linguistics, data analysis, and humanities research.

## Project Objectives

- Automate text extraction from a collection of PDF documents.
- Process digitally generated and scanned document content.
- Reduce unnecessary OCR processing through conditional extraction logic.
- Identify recurring linguistic patterns using configurable regular expressions.
- Extract keywords together with their surrounding textual context.
- Analyze lexical associations and recurring grammatical constructions.
- Categorize extracted information according to a thematic analytical framework.
- Generate structured, multi-sheet Excel reports for further analysis.
- Support reproducible corpus-assisted qualitative research.

## Project Highlights

| Characteristic | Description |
|---|---|
| Corpus size | More than 25 government documents |
| Document period | 2003–2006 |
| Source format | PDF |
| Programming language | Python |
| Analytical categories | 8 |
| Extraction methods | Native PDF extraction and selective OCR |
| Analysis methodology | Rule-based text mining |
| Output format | Structured Excel workbook |
| Development environment | Google Colab |
| Project type | Independent interdisciplinary research |

## Technology Stack

| Technology | Application |
|---|---|
| Python | Core pipeline implementation |
| PyMuPDF (fitz) | PDF parsing and native text extraction |
| Tesseract OCR | Optical character recognition |
| pytesseract | Python interface to Tesseract |
| Pillow (PIL) | Image processing and OCR preparation |
| Pandas | Structured data processing and aggregation |
| Regular Expressions (re) | Linguistic pattern matching and text normalization |
| collections.Counter | Frequency and collocation analysis |
| pathlib and os | File management and input validation |
| tqdm | Progress tracking |
| XlsxWriter | Multi-sheet Excel report generation |
| Google Colab | Development and execution environment |

## Research Corpus

The original research corpus consists of more than 25 publicly circulated United States government documents produced between 2003 and 2006.

These documents include:

- Presidential speeches.
- Congressional records.
- Government press releases.
- Policy announcements.
- Public remarks.
- Legislative documents.

The documents were selected according to their relevance to the research topic.

Public document archives include:

- [GovInfo — U.S. Government Publishing Office](https://www.govinfo.gov/)
- [Congress.gov](https://www.congress.gov/)

The original research corpus is not redistributed as part of this repository. Users can supply their own PDF collections and modify the document paths and analytical configuration accordingly.

## System Architecture

The pipeline follows a modular document-to-data architecture:

1. PDF document input and validation.
2. Native PDF text extraction.
3. Conditional OCR processing.
4. Text normalization and sentence segmentation.
5. Configurable regex-based pattern extraction.
6. Keyword-in-context analysis.
7. Collocation and agency pattern analysis.
8. Structured data aggregation.
9. Automated Excel report generation.
10. Human interpretation of extracted evidence.

## Core Features

### 1. Batch PDF Document Processing

The pipeline processes multiple PDF documents using a predefined collection of file paths.

Input validation checks whether the specified files exist before processing.

The document processing workflow records extracted text, document filenames, character counts, and extraction methods.

### 2. Native PDF Text Extraction

PyMuPDF is used to extract embedded text directly from PDF pages.

Native extraction is prioritized because it is generally more computationally efficient than image-based optical character recognition.

The implementation supports optional page limits for testing and processing selected document ranges.

### 3. Selective Optical Character Recognition

The pipeline implements conditional OCR logic for documents with insufficient embedded text or documents explicitly identified as requiring OCR.

The extraction process initially attempts native PDF text extraction. When OCR fallback is triggered, pages with insufficient embedded text are rendered as images and processed using Tesseract.

Pillow is used to prepare rendered page images for OCR processing.

Pages containing adequate native text can retain their extracted content without undergoing unnecessary OCR processing.

This approach combines native and image-based extraction while reducing unnecessary processing where possible.

### 4. Text Normalization and Preprocessing

Extracted document text undergoes preprocessing to improve consistency before linguistic analysis.

The implementation includes:

- Repairing certain hyphenated line breaks.
- Normalizing carriage returns.
- Rule-based sentence segmentation.
- Regular-expression-based tokenization.
- Case normalization during lexical analysis.

These transformations support more consistent pattern matching across documents.

### 5. Configurable Analytical Codebook

The pipeline defines a structured codebook containing eight thematic categories.

Each category contains a collection of regular expressions representing relevant linguistic patterns.

| Category | Analytical Purpose |
|---|---|
| Representation and Visibility | Political participation and public representation |
| Moral Justification | Freedom, democracy, rights, and moral framing |
| Security and Dependency | Security, protection, violence, and dependency |
| Legalist Rhetoric | Legal rights, constitutional language, and justice |
| Development and Aid | Education, assistance, funding, and development |
| Paternalism | Support, assistance, and externally framed empowerment |
| Modality and Authority | Obligation, certainty, and authoritative language |
| Agency and Voice | Linguistic constructions associated with agency |

The codebook provides a configurable mechanism for identifying patterns according to the research context.

The same architecture could be adapted to other research domains by modifying the analytical categories and associated regular expressions.

### 6. Regular Expression Pattern Matching

The pipeline evaluates sentences against the predefined analytical codebook using Python's regular expression library.

Pattern matching is performed case-insensitively to accommodate capitalization differences across documents.

Each extracted match retains associated contextual information, including:

- Source document.
- Analytical category.
- Regular expression pattern.
- Matched text.
- Complete source sentence.
- Keyword-in-context excerpt.

This supports traceability between extracted patterns and their originating documents.

### 7. Keyword-in-Context Extraction

Keyword-in-context (KWIC) extraction captures surrounding words associated with identified matches.

Rather than producing isolated keyword counts, the pipeline retains contextual excerpts that can assist qualitative interpretation.

The extracted information supports investigation of recurring lexical associations, rhetorical constructions, and contextual differences in language use.

### 8. Collocation Analysis

The pipeline performs lexical association analysis around selected target expressions.

Python's `collections.Counter` is used to aggregate recurring tokens occurring within a defined context window.

The resulting frequency-based associations provide evidence of recurring linguistic environments surrounding research-relevant expressions.

### 9. Rule-Based Agency Analysis

The implementation examines selected relationships between target expressions and predefined verbs.

The analytical rules investigate constructions involving women as potential subjects or recipients of actions.

Extracted examples retain their source documents, associated sentences, pattern classifications, and matched verbs.

This functionality supports the qualitative investigation of agency, voice, and grammatical positioning.

The implementation uses lexical and positional heuristics rather than a trained syntactic parsing model. Extracted patterns therefore require human interpretation.

### 10. Structured Data Processing

Pandas DataFrames are used to organize extracted information into structured analytical tables.

The processing workflow includes:

- Document-level metadata.
- Categorized pattern matches.
- Frequency counts.
- Collocation frequencies.
- Agency pattern records.
- Document-level summaries.
- Category-level summaries.
- Pivot-table aggregation.

This transforms unstructured document content into structured research data suitable for further investigation.

### 11. Automated Excel Reporting

The final stage generates a multi-sheet Excel workbook using Pandas and XlsxWriter.

The generated workbook is named:

`quote_bank_final.xlsx`

The workbook includes:

| Output | Description |
|---|---|
| Extracted matches | Pattern matches, source sentences, and contextual excerpts |
| Counts | Pattern frequencies organized by document and category |
| Meta | Document extraction metadata |
| Category-specific worksheets | Extracted records separated by analytical theme |
| Collocations | Frequency-based lexical associations |
| Agency_Frames | Extracted agency-related linguistic constructions |
| Summary_by_file | Aggregated document-level results |
| Summary_by_category | Aggregated thematic frequencies |

The structured output enables filtering, comparison, qualitative review, and additional statistical or visual analysis outside the Python environment.

## Research Application

The original application investigated recurring linguistic patterns within United States government discourse concerning Iraqi women's empowerment during the early years of the Iraq invasion.

The computational workflow supported a qualitative research methodology combining corpus analysis with Critical Discourse Analysis (CDA).

The research investigated three principal themes:

1. Moral justification.
2. Representation and visibility.
3. Agency and voice.

The automated extraction process provided categorized linguistic evidence and frequency data to support the subsequent qualitative interpretation.

## Selected Research Results

The original research identified several recurring lexical patterns within the analyzed corpus.

### Moral Justification

| Expression | Reported Frequency |
|---|---:|
| Freedom | 91 |
| Democracy | 85 |
| Human rights | 45 |

### Representation and Visibility

| Expression | Reported Frequency |
|---|---:|
| Parliament / assembly / council | 87 |
| Vote / voting | 86 |
| Elections | 49 |
| Participation | 42 |

### Agency and Authority

| Expression | Reported Frequency |
|---|---:|
| Iraqi women | 163 |
| Help / helping | 68 |
| We can / we must / we should | 50 |
| We will | 32 |
| Empower / empowerment | 28 |

These figures represent selected findings reported in the associated academic research.

They illustrate how structured text extraction and frequency-based analysis can provide evidence for subsequent qualitative investigation.

The computational pipeline identifies patterns; it does not independently determine their political, historical, or ideological meaning.

## Repository Structure

- `document_analysis_pipeline.ipynb` — Complete Python implementation and analytical workflow.
- `requirements.txt` — Python package dependencies.
- `.gitignore` — Excluded local and generated files.
- `README.md` — Project documentation.

Optional directories may include:

- `sample_documents/` — Publicly shareable example PDF documents.
- `outputs/` — Example generated analytical workbooks.
- `visualizations/` — Selected research visualizations.

## Running the Project

### Option 1 — Google Colab

The original project was developed using Google Colab.

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `document_analysis_pipeline.ipynb`.
3. Run the environment setup and dependency installation cells.
4. Upload the PDF documents to the Colab environment.
5. Update the `PDFS` list to match the uploaded document filenames.
6. Customize the analytical `CODEBOOK` and verb configuration if necessary.
7. Execute the notebook cells sequentially.
8. Download the generated `quote_bank_final.xlsx` workbook.

### Option 2 — Local Python Environment

Install Python and Tesseract OCR.

Install the Python dependencies:

`pip install -r requirements.txt`

Launch Jupyter Notebook:

`jupyter notebook`

Open `document_analysis_pipeline.ipynb`.

Replace the original Google Colab file paths with paths appropriate to the local environment.

The Colab-specific package installation commands should be skipped or adapted when running locally.

Execute the notebook sequentially to generate the analytical workbook.

### OCR Requirements

Tesseract OCR must be installed separately from the Python `pytesseract` package.

Installation documentation is available from the [official Tesseract OCR project](https://github.com/tesseract-ocr/tesseract).

## Independent Contributions — Lana Al-Shaikhli

This project was independently designed and implemented to support an academic research requirement outside the computer science curriculum.

My contributions included:

- Identifying the need for automated document analysis.
- Designing the overall computational methodology.
- Developing the Python document processing pipeline.
- Implementing native PDF text extraction.
- Developing conditional OCR and page-processing logic.
- Creating the thematic analytical codebook and regular expressions.
- Implementing text normalization and tokenization.
- Developing KWIC extraction and contextual pattern matching.
- Implementing collocation frequency analysis.
- Developing rule-based agency pattern extraction.
- Organizing analytical results using Pandas.
- Automating structured Excel report generation.
- Interpreting extracted evidence within the academic research framework.

The project demonstrates the independent application of computer science and computational methods to a real-world interdisciplinary research problem.

## Limitations

- Rule-based text matching is dependent on the predefined analytical vocabulary.
- Regular expressions cannot reliably resolve every grammatical or semantic ambiguity.
- OCR quality depends on source document quality.
- The extraction heuristic may not identify every scanned page within mixed-format documents.
- Frequency counts do not independently establish contextual or ideological meaning.
- The research corpus is limited to selected English-language documents.
- Qualitative interpretation remains necessary to evaluate extracted evidence.
- The original implementation requires manual configuration of document paths and research-specific analytical rules.

## Future Improvements

- Automatic PDF directory discovery.
- More robust page-level OCR detection.
- External JSON or YAML configuration for analytical codebooks.
- Improved tokenization and lemmatization using spaCy or NLTK.
- Dependency parsing for more advanced grammatical analysis.
- Named entity recognition.
- Interactive data visualization dashboards.
- Automated validation and testing.
- Configurable command-line interface.
- Web-based document analysis interface.
- Integration of machine learning-based text classification and semantic analysis.

## Skills Demonstrated

Python programming, document processing, optical character recognition, rule-based natural language processing, text mining, information extraction, regular expressions, computational linguistics, data preprocessing, data aggregation, research automation, experimental methodology, and independent software development.

## Academic Context

**Developer and Researcher:** Lana Al-Shaikhli

**Institution:** American University of Sharjah (AUS)

**Course:** Advanced Academic Writing — ENG 204

**Semester:** Fall 2025

**Project Type:** Independent computational research initiative

**Associated Research:** *The Language of Liberation: U.S. Discourse, Iraqi Women, and the Postcolonial Politics of Empowerment.*

## Acknowledgments

This project utilizes open-source Python libraries and publicly circulated historical government documents.

The underlying research and computational methodology were developed for academic purposes.
