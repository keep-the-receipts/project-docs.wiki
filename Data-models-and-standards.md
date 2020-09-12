| Name | Description | Activities |
|------|-------------|------------|
| [Abstract records of amounts](#abstract-records-of-amounts) | Each individual currency amount is a record. | This is the model currently targeted by the PSAM and OpenUp partnership |
| [Open Contracting Data Standard](https://standard.open-contracting.org/latest/en/) | | |

## Abstract records of amounts

This format is intended to be the least amount of cleaning needed to be able to search, filter and sort the data, while handling the fact that the source data contains merged cells where there are multiple values in the same field corresponding to a single currency amount.

This format does not attempt to normalise different ways of writing the same supplier or director name, or even well-defined fields like CIPC or CSD numbers. We can create a separate repository with the data cleaned to such an extent.

This format does not attempt to represent multiple values, like multiple directors as distinct values associated with a single amount. Another format can do that.

### Tabular formats

In tabular formats like CSV or Excel spreadsheets, each record is a row. Fields that have multiple values associated with that amount must contain all the values on one cell, not on subsequent rows.


#### Multiple values in a field

Multiple values should ideally be placed on different lines inside the cell. In LibreOffice Calc, a new line can be created using Control+Enter while editing the cell.

This happens e.g. when multiple director names are given for one order with one company; or when multiple units are part of the same order, e.g. 1l and 500ml bottles.

If the data was not split onto multiple lines in the source document, don't split it when extracting from PDF.