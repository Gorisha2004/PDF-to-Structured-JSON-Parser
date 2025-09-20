# PDF Parser and JSON Converter

## Description

This Jupyter Notebook parses a PDF document, extracts structured content including paragraphs, sections, subsections, tables, chart captions, and images, and saves the output as a hierarchical JSON file. Images are saved separately.

## Dependencies

- Python 3.x
- pdfplumber
- (Optional: matplotlib, pillow if you use for any image processing)

## Installation

Use the following command to install all required packages:

pip install pdfplumber

## Usage

1. Open the notebook (`pdf_to_json.ipynb`) in Jupyter Notebook or JupyterLab.
2. Update the `pdf_path` variable in the first cell to the path of your PDF.
3. Run all cells.  
4. After execution, generated JSON (`output.json`) and any extracted images (in the `extracted_images` folder) will appear in your current directory.

## Notes

- No command-line usage needed—everything works interactively in Jupyter.
- The notebook demonstrates all processing steps with code cells and inline explanations.
- Output files are ready to use after you run the notebook.
