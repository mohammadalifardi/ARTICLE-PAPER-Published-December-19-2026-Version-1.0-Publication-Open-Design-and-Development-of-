# Design and Development of a Multilingual AI-Assisted Translation System with Terminology Management and Document Processing

## Overview

This project presents the design and development of a multilingual AI-assisted translation system designed to support translation workflows through artificial intelligence, terminology management, and document processing.

The system combines AI-powered translation capabilities with terminology storage, document handling, and translation history management. Its purpose is to provide a practical web-based environment that helps users manage translation tasks and maintain terminology consistency throughout their work.

The project is implemented using Python and Flask, with SQLite for database management and OpenRouter API integration for AI-assisted translation.

## Article reaserch

**Title:** Design and Development of a Multilingual AI-Assisted Translation System with Terminology Management and Document Processing

**Author:** Mohammad Ali Fardi Anarjan

**Publication Type:** Resource type
Publication

Publisher
Zenodo

Languages
English

**Repository:** [AI Translation Assistance Flask](https://github.com/mohammadalifardi/AI-translation-assistance-flask)

**DOI:** https://doi.org/10.5281/zenodo.25410156

**DOI:** 10.5281/zenodo.25410156


## Key Features

### 1. AI-Assisted Translation
- AI-powered translation through the OpenRouter API.
- Support for multilingual translation workflows.
- Integration with a language model for generating translations.

### 2. Terminology Management
- Add new terms to the terminology database.
- Retrieve and search stored terminology.
- List saved glossary entries.
- Remove terminology entries.
- Support terminology consistency during translation workflows.

### 3. Document Processing
- Upload and process PDF documents.
- Extract text from Word (DOCX) documents.
- Process plain text (TXT) files.
- Support document-based translation workflows.

### 4. Translation History
- Store translation records in an SQLite database.
- Search previous translation records.
- Retrieve translation history.
- Track the number of stored translation records.

### 5. Export Functionality
- Export translation records in CSV format.
- Support easier organization and review of translation data.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Flask | Web application framework |
| SQLite | Database management |
| OpenRouter API | AI-assisted translation |
| GPT-4o-mini | Language model used through OpenRouter |
| pypdf | PDF text extraction |
| python-docx | Word document processing |
| CSV | Exporting translation records |

## System Architecture

The application is organized around several main components:

1. **Web Application Layer:** Handles user interactions and application routes through Flask.
2. **AI Translation Layer:** Communicates with the OpenRouter API to generate translations.
3. **Terminology Management Layer:** Stores, retrieves, searches, and manages glossary entries.
4. **Document Processing Layer:** Extracts text from PDF, DOCX, and TXT files.
5. **Database Layer:** Uses SQLite to store translation history and terminology information.
6. **Export Layer:** Provides CSV export functionality for translation records.

## Research Objectives

The main objectives of this project are:

- To develop a web-based AI-assisted translation system.
- To integrate artificial intelligence into practical translation workflows.
- To provide terminology management functionality for improving terminology consistency.
- To support document processing for common file formats.
- To implement translation history management and data export features.
- To explore the intersection of Translation Studies, Artificial Intelligence, and Natural Language Processing.

## Related Projects

- [AI Translation Assistant – Flask](https://github.com/mohammadalifardi/AI-translation-assistance-flask)
- [AI Translation Assistant – Streamlit](https://github.com/mohammadalifardi/AI-Translation-Assistant-python-streamlit)

## Research Areas

- Artificial Intelligence
- AI-Assisted Translation
- Machine Translation
- Natural Language Processing (NLP)
- Multilingual Translation
- Terminology Management
- Document Processing
- Language Technology

## Author

**Mohammad Ali Fardi Anarjan**

Backend Developer | Python | Django | Flask | AI-Assisted Translation | Language Technology

GitHub: [mohammadalifardi](https://github.com/mohammadalifardi)

## Citation

If you use or refer to this research, please cite it as follows:

Fardi Anarjan, M. A. (2026). *Design and Development of a Multilingual AI-Assisted Translation System with Terminology Management and Document Processing*. Zenodo. https://doi.org/ADD_YOUR_ZENODO_DOI_HERE

## License

Please refer to the repository's license file for the applicable terms of use.
