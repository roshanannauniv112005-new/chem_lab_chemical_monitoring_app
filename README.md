# chem_lab_chemical_monitoring_app
Wizard Suite chemical lab monitoring app
A local web app for managing chemical processes, tank sequences, tank readings, and related documents.
Features
- Manage chemical processes and tank sequences.
- Record tank parameters and view trends.
- Upload process documents or add notes:
  - TP — Testing Procedure
  - CP — Chemical Preparation
  - TDS — Technical Data Sheet
  - MSDS — Safety Data Sheet
- Summarize searchable PDF attachments with summaries tailored to each document type.
Run Locally
Open login.html in a browser to use the demo.

For better compatibility, run a local web server from the project directory:
python3 -m http.server 8000
Then visit http://localhost:8000/login.html.
PDF Summaries
Summaries extract relevant information from PDFs, but can miss context or misread complex tables and layouts. Scanned, image-only PDFs may need OCR.

Always check extracted content against the original document. Summaries do not verify technical accuracy or replace approved procedures, supplier documents, or safety guidance.
Sample PDFs
Sample CP, TDS, and MSDS PDFs are in output/pdf/. They contain fictional training data and are not for real chemical use.
Development Check
Check JavaScript syntax with Node.js:
node --check chemlab_drilldown.js
