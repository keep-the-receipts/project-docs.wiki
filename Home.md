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
5. Clean up the data into the [Abstract Records of Amounts](Data-models-and-standards#abstract-records-of-amounts) format

Screencast: Tabula and LibreOffice Calc tips and tricks for extracting and cleaning the data
[![Extracting tables from PDFs](https://i.imgur.com/abMhZMb.png)](https://youtu.be/mIplC_sIeHs)



## Resources

- [Procurement guide](procurement.vulekamali.gov.za/) - learn about the rules and data around government spending on goods and services
- [Guide to Covid19 Procurement Data Collection, Publication & Visualization #public](https://docs.google.com/document/d/1VTqbBRuxEH3N1wLo5ozDFqLYNzMhxqOMh-bD6U1IYq0/edit?ts=5f50a352)
- [Open Contracting Data Standard](https://www.open-contracting.org/data-standard/)
