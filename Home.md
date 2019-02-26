Welcome to the bids-on-flywheel wiki!

There are three major tasks that can be completed with this toolset. 

1. Query flywheel for a project's BIDS data
2. Edit a CSV of the BIDS data
3. Validate your changes and upload them back to flywheel


***

0a. Make sure you have the flywheel [CLI](https://flywheelio.zendesk.com/hc/en-us/articles/360008162214-Installing-the-Command-Line-Interface-CLI-) and [SDK](https://pypi.org/project/flywheel-sdk/) installed. Note that this is `flywheel-sdk` and NOT `flywheel`.

0b. Download the package from pip
```
pip install flywheel-bids-tools
```
OR
[Clone or download](https://help.github.com/en/articles/cloning-a-repository) this repository to your machine.

1. Query for a project on Flywheel and download a `.csv` of the result, as in [this notebook](https://github.com/PennBBL/bids-on-flywheel/blob/master/Querying_BIDS_Validity.ipynb). tl;dr use the command line tool like so:
```
query-bids <your_query_string> <path/to/your/desired/output.csv>
```

2. Edit the values in the cells in Excel or otherwise to make them BIDS-valid. Remember to save the output back out to a `.csv` and not `.xlsx`

3. Check that your changes are valid for each column and upload the changes, as in [this notebook](https://github.com/PennBBL/bids-on-flywheel/blob/master/Validating_and_Uploading_Your_BIDS_Changes.ipynb). tl;dr, run the command line tool like so:
```
upload-bids <your_original_bids_file.csv> <your_modified_bids_file.csv>
```

The `validate_bids_changes.py` script leaves behind a data provenance text file logging the changes you made by row and column ([example](https://github.com/PennBBL/bids-on-flywheel/blob/master/scripts/provenance.txt)).

For a step-by-step breakdown of how to manipulate BIDS using the Flywheel SDK and python, see [this lengthy notebook](https://github.com/PennBBL/bids-on-flywheel/blob/master/Checking_BIDS_Data_in_Python.ipynb).