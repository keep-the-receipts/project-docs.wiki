# Extracting COVID-19 contracting data

These tasks are intended to get the COVID-19 procurement data ready for analysis and importing to keepthereceipts.org.za for easy exploration.

## ~~1. Extract Tables of order records from PDF to CSV~~

~~See [Getting started](https://github.com/keep-the-receipts/data-extraction/blob/master/README.md#basic-steps-to-get-started)~~

~~See [video](https://www.youtube.com/watch?v=c4rBE-BUiv0&feature=emb_title)~~

~~Please also read the [Frequently Asked Questions](https://github.com/keep-the-receipts/data-extraction/blob/master/README.md#faq) before starting for common issues.~~

All opportunities for this task have been claimed

## 2. Review open pull requests for extracted files

[![How to review data extraction tasks](http://i3.ytimg.com/vi/KAoQswQZkvg/hqdefault.jpg)](https://youtu.be/KAoQswQZkvg)


- **Who can take this task?** Anyone who has had one of their pull requests to this repository merged.
- **How do I complete this task?**
  - If you have been given merge rights (it will show a Merge button), you can merge.
  - If you have not, comment on the pull request for any necessary corrections, or comment "Meets review guidelines - ready to merge".

1. Comment on the pull request that you are reviewing it
2. Review files according to the [review guidelines](https://github.com/keep-the-receipts/data-extraction/blob/master/README.md#pull-request-review-checks) and request changes or merge. 
3. Once the PR has been merged, if it includes all the tables required from the original file, ensure the issue is closed. Easiest way to access the issue is to click on the hyperlinked number (e.g. #123) and then clicking Close at the bottom. Sometimes this will already be done if the pull request referenced the issue in a particular manner.
4. Drag the task to the "Data passes visual inspection" column on the [project board](https://github.com/orgs/keep-the-receipts/projects/1) when merged.

## 3. Ensure the files are in their correct locations and names

[![Ensuring files are in the correct location](http://i3.ytimg.com/vi/zBNsxgDXFLc/hqdefault.jpg)](https://youtu.be/zBNsxgDXFLc?t=75)

- **Who can take this task?** Anyone
- **How do I complete this task?** Make a Pull Request referring to this task
- **Which files can I do this on?** Do this for the already-merged pull requests, or for your own not-yet-merged pull requests.

[Correct file locations and names](https://github.com/keep-the-receipts/project-docs/wiki/Data-models-and-standards#file-locations) for the data extraction repository

1. Check if there's an issue for a file in the wrong location
2. Create an issue for a file you'd like to move
3. Comment that you're moving it.
4. Create a pull request with your move to the correct location, referencing the issue number like "Fixes #123"


## 4. Name columns that fit in our defined data model and clean specific columns

[![Ensuring files are in the correct location](http://i3.ytimg.com/vi/zBNsxgDXFLc/hqdefault.jpg)](https://youtu.be/zBNsxgDXFLc?t=181)

- **Who can take this task?** Anyone
- **How do I complete this task?** Make a Pull Request referring to this task
- **What skills do I need?** Spreadsheet or other data manipulation tools supporting CSV
- **Which files can I do this on?** Do this for the already-merged pull requests. Do not do this for your un-merged extraction tasks - we would like an initial merged version representing the data as-is, then we can clean columns in a separate pull requests. This will provide a history of changes to the file which is important to know where errors crept in later.

See the [defined columns](Data-models-and-standards#abstract-records-of-amounts) format)

### Unknown columns

For columns that don't fit in the data model, [check if there's already an issue prefixed with `Column needed`](https://github.com/keep-the-receipts/procurement-portal-backend/issues) for this sort of column, otherwise create one with details of your example (which file, copy or screenshot of the column heading and a range of example values)

### Format the renamed columns to be imported according to the specification

Clean the columns to be imported according to the [Abstract Records of Amounts](Data-models-and-standards#abstract-records-of-amounts) format

**Do not clean any more columns than are specified in [Abstract Records of Amounts](Data-models-and-standards#abstract-records-of-amounts)** - the data-extraction repository is intended to represent the original data, but make allow importing Rand amounts as decimals and dates as dates. Any further cleaning introduces interpretation. Copy the file to a different repository for the specific cleaning you are doing.

**Avoid losing information** - if there are values in the columns cleaned here that can't fit the specification, like `Not available` in Rand  or data columns, rather

1. duplicate the column
2. rename one of those and keep the original name on the other
3. clean the renamed column. Delete the values that can't fit the specification in the cleaned column and leave them in place in the other column.
4. Save as CSV with comma as delimiter (And UTF-8 as encoding, if you see that option)


## 5. Review Pull Requests for correct file location, column renaming and specific column cleaning

Same as [reviewing PRs for data extraction tasks](#2-Review-open-pull-requests-for-extracted-files) but also review to check it's consistent with the instructions of the relevant task




## 6. Prepare the metadata for uploading to data.keepthereceipts.org.za

- **Who can take this task?** Anyone.
- **How do I complete this task?** Comment on the **issue**.
- **Which files should I do this for?** Look for issues that are left of the _Data uploaded to portal_ column on the [data extraction project board](https://github.com/orgs/keep-the-receipts/projects/1)

See the upload task for where this information will be used and how it should be prepared.

| Field | How to fill it |
|-------|----------------|
| Repository | `PSAM/OpenUp and volunteers first-pass` for the pass-1 files of this collaboration project |
| Current version | Leave blank - it gets set automatically on save |
| Name | Descriptive name of this file to distinguish from other files, e.g. `Free State Provincial Treasury pass 1` or `Eastern Cape all departments` |
| Description | Short description of what this file represents - e.g. `COVID-19 orders by Free State Provincial Treasury uploaded to OCPO website as PDF` |
| Provenance | Summary of the journey of this data from where we got it to uploading, including handles of those involved, e.g. Downloaded PDf from OCPO; Lali-Sed extracted CSV from PDF; Fred Bloggs renamed and formatted columns for import. |
| Online source | The original source URL |
| Trusted archive URL | Make archive.org visit the Online source URL by pasting the URL into their [Save Page Now](https://archive.org/web/) feature |
| Dataset version description | `Initial version` is fine for the first upload. |
| File | Upload the CSV there |


## 7. Import a file to data.keepthereceipts.org.za

- **Who can take this task?** Anyone who has been given admin access to data.keepthereceipts.org.za
- **How do I complete this task?** Complete uploading the file and checking it on keepthereceipts.org.za
- **Which files should I do this for?** Look for issues that are left of the _Data uploaded to portal_ column on the [data extraction project board](https://github.com/orgs/keep-the-receipts/projects/1) that already have metadata, renamed and cleaned columns - see tasks above for what they would look like.

[![Cleaning and uploading extracted datasets to keepthereceipts.org.za](http://i3.ytimg.com/vi/zBNsxgDXFLc/hqdefault.jpg)](https://youtu.be/zBNsxgDXFLc?t=710)

1. Comment on the issue that you are uploading it, and assign yourself in addition to other assignees.
2. Create a new dataset for each file that has not been uploaded including the metadata prepared in the previous task.
3. Visit https://keepthereceipts.org.za and check that the file looks right - that the key columns are working properly.
4. Drag the task to the _Data uploaded to portal_ column on the project board when uploaded.
5. Thank the contributors in a comment on the issue let them know that it's available on keepthereceipts.org.za when done. Ideally with a link to the data filtered to show that dataset.


### Corrections

Corrections to alread-uploaded files are added as **new dataset versions** to the existing dataset, with a note in the version description explaining what is being corrected - e.g. "Fix buyer_name column".

# Other task options

You are not restricted to any dataset. Just explore something you're keen on, explore one of the questions posed below, contribute to the keepthereceipts.org.za code, or build something of your own!

These tasks are not eligible for Hacktoberfest contributions.

## Analysis, visualisation

It would be very cool if you outline what you're doing at https://hackdash.org/dashboards/keepit and showcase what's done in screenshots or a video posted to your hackdash project

### Specific questions

#### Detail on water-related contracts

There are various community groups looking at water delivery in districts of the Eastern Cape, for instance. Getting information from DWS, the Water Boards or municipalities about deliveries/contracts/SLAs is nearly impossible but matching contracts to community observations might enable us to get somewhere. Sarah Baartman/Makana, Instika Yethu, Ngqushwa, Great Kei, Mbasha, Mnquma.

##### Compare suppliers and declarations of interests

[Declarations of interests](https://www.pa.org.za/interests/) (businesss etc owned by ministers that could cause conflict of interest)

#### Can we enhance the data with director names/IDs/addresses where this is not already included?

#### Who are the top 5 suppliers by contract size and scope per province?

#### More questions

Questions can be posed and found to explore on https://github.com/keep-the-receipts/data-questions/issues

When posing a question, make sure to provide contact details if you'd like someone to collaborate.

## Contribute to the keepthereceipts.org.za code

Have a look at the open issues and discuss implementation options with the maintainers as comments

- https://github.com/keep-the-receipts/keepthereceipts-frontend
- https://github.com/keep-the-receipts/procurement-portal-backend/issues