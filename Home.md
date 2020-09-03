The COVID-19 procurement data is at http://ocpo.treasury.gov.za/COVID19/Pages/default.aspx - (the national and provincial links are in the header)

The files there are all PDFs, but there is a lot of important data in tables. We are extracting the data to a consistent format for easier search, analysis, and whatever else you come up with!

It's not 100% clear right now whether each row represents one transaction (i.e. a bank payment), one line item (e.g. an item on an invoice), one contract, all the payments to one supplier in one month, or for all of COVID-19. It's probably a mix.

The long term goal of this is to show how useful this data is, and normalise public access to this sort of data so that all procurement becomes completely transparent, making corruption much harder.

[Project board](https://github.com/orgs/South-Africa-Government-Procurement/projects/1)

## The task

1. Take a PDF from the OCPO [National](http://ocpo.treasury.gov.za/COVID19/Pages/Reporting-National-Departments.aspx) or [Provincial](http://ocpo.treasury.gov.za/COVID19/Pages/Reporting-Provincial-Government.aspx) files
2. Check if text can be extracted into tables (e.g. using [Tabula](https://tabula.technology/) or your favourite tool)
3. If there's no text, only images of text, or if the text is too garbled, first OCR, then it should be extractable as tables
4. Extract text to tables
5. Clean up the data so that there is exactly one row per "Procurement process" and columns are named consistently

Screencast: Tabula and LibreOffice Calc tips and tricks for extracting and cleaning the data
[![Extracting tables from PDFs](https://i.imgur.com/abMhZMb.png)](https://youtu.be/mIplC_sIeHs)

## Proposed target data format:

the columns available vary significantly but I think what's almost always available is
- supplier name
- amount

what's sometimes available in a column or a section heading is
- description of goods
- department
- period - e.g. 1-Mar or May
- facility e.g. hostpital name
- province or national department name
- supplier Central Supplier Database (CSD) number
- director names
- Supplier address
- District name (health or municipality?)

One spreadsheet per file, and one worksheet per "dataset" where a "dataset" is one table structure in a file. So if a file has the same table across many pages, that can be one dataset. If a PDF has 7 different table structures, each for a different provincial department, for example, it'd have 7 different "datasets". 

I think that'd help because of the variety in available columns from one table to the next, and people don't have to manually ensure all possible columns are present in the same order to get all the tables from a PDF into the same arrangement. The import tool can pick from what's available and use that.

Alternatively, CSVs in a folder structure similar to the spreadsheets and worksheets arrangement described here might make comparison of multiple proposals of a file easier.

## Resources

- [Procurement guide](procurement.vulekamali.gov.za/) - learn about the rules and data around government spending on goods and services
- [Guide to Covid19 Procurement Data Collection, Publication & Visualization #public](https://docs.google.com/document/d/1VTqbBRuxEH3N1wLo5ozDFqLYNzMhxqOMh-bD6U1IYq0/edit?ts=5f50a352)
- [Open Contracting Data Standard](https://www.open-contracting.org/data-standard/)
