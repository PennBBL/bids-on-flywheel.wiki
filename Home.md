Welcome to the bids-on-flywheel wiki!

The major tasks that can be completed with this toolset are:

1. Query flywheel for a project's BIDS data
2. Group the changes if necessary
3. Edit a CSV of the BIDS data
4. Ungroup your changes if grouped
5. Validate your changes and upload them back to flywheel


***

0a. Make sure you have the flywheel [CLI](https://flywheelio.zendesk.com/hc/en-us/articles/360008162214-Installing-the-Command-Line-Interface-CLI-) and [SDK](https://flywheel-io.github.io/core/branches/master/python/getting_started.html) installed. Note that this is `flywheel-sdk` and NOT `flywheel`.

0b. Download the package from pip
```
pip install flywheel-bids-tools
```
OR

[Clone or download](https://help.github.com/en/articles/cloning-a-repository) this repository to your machine.

***

1. Query for a project on Flywheel and download a `.csv` of the result, as in [this notebook](https://github.com/PennBBL/bids-on-flywheel/blob/master/notebooks/Querying_BIDS_Validity.ipynb). tl;dr use the command line tool like so:
```
query-bids -proj <the project to search for> -out <path/to/your/desired/output.csv>
```
2. If necessary, group your query by any number of columns; this will effectively map your changes to multiple rows of changes if need be:
```
group-query -input <path/to/your/query.csv> -output <path/to/your/desired/grouped/output.csv> -groups <column1 column2 column3 ...>
```
You can see the grouping process demonstrated in Python [here](https://github.com/PennBBL/bids-on-flywheel/blob/master/notebooks/Grouped%20Editing.ipynb)

3. Edit the values in the cells in Excel or otherwise to make them BIDS-valid. Remember to save the output back out to a `.csv` and not `.xlsx`

4. Ungroup the changes if you used the grouping tool:
```
ungroup-query -grouped <path/to/your/original/grouped.csv> -mod <path/to/your/modified/grouped/csv> -orig <path/to/original.csv> -output <path/to/your/desired/output.csv>
```
5. Check that your changes are valid for each column and upload the changes, as in [this notebook](https://github.com/PennBBL/bids-on-flywheel/blob/master/notebooks/Validating_and_Uploading_Your_BIDS_Changes.ipynb). tl;dr, run the command line tool like so:
```
upload-bids <path/to/your/original.csv> <path/to/your/modified/ungrouped.csv>
```

The `validate_bids_changes.py` script leaves behind a data provenance text file logging the changes you made by row and column.

For a step-by-step breakdown of how to manipulate BIDS using the Flywheel SDK and python, see [this lengthy notebook](https://github.com/PennBBL/bids-on-flywheel/blob/master/notebooks/Checking_BIDS_Data_in_Python.ipynb).