This page gives an overview of how the payments are processed.


# Basics
## How is the processing triggered?
We use [Celery](http://www.celeryproject.org/) to download and process payment files in regular time intervals. The Celery tasks are defined in ```tq_website/tasks.py```.
The following Celery tasks are responsible for the payment system:
- Task to download the new transactions from PostFinance.
- Task to parse the downloaded transactions and insert them into the database.
- Task to process payments.

## How and where are the transactions stored?
- The information about the transactions are stored on an SFTP server maintained by PostFinance.
- The data format is called [ISO 20022](https://www.six-interbank-clearing.com/dam/downloads/en/standardization/iso/swiss-recommendations/implementation-guidelines-camt.pdf). It is XML based.
- The downloaded files are saved in ```BASE_DIR/FDS_DATA_PATH```, where ```BASE_DIR``` and ```FDS_DATA_PATH``` are stored inside ```tq_website/settings.py```. (```BASE_DIR``` is the project root directory, ```FDS_DATA_PATH = fds_data```)
- Processed files are marked by appending ```.processed``` to the filename.

## High level procedure
First, the payments are fetched and saved. Involved files: 
- The payments to our bank account are fetched from an SFTP server from PostFinance.
- The XML files are parsed and for each transaction, a Payment object is inserted into the database. Afterwards, the XML file is marked as processed.
- Debit transactions (money that goes out of our account) are marked as ```IRRELEVANT```, 

## Which files are involved?
- ```tq_website/tasks.py```: contains the Celery tasks
- ```payments/postfinance_connector.py```: Contains code to download XML files from a PostFinance SFTP server and extract payments from them