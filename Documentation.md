# Welcome to the gcsv2json (Google Spreadsheet CSV to JSON) documentation!

## What is gcsv2json?

[Google CSV to JSON converter (https://gcsv2json.now.sh/)](https://gcsv2json.now.sh/) is a REST API, that converts a single Google Spreadsheet published to the web in CSV format to JSON format.

## How to publish a Google Sheet to CSV?

This is how you publish your Google Spreadsheet to the web in CSV format:

1. Go to Google Sheets and open or create your Google Spreadsheet
![open or create your Google Spreadsheet](https://gcsv2json.now.sh/images/gcsv2json_export_01.jpg)

2. Publish your Google Spreadsheet as a CSV
![Publish your Google Spreadsheet as a CSV](https://gcsv2json.now.sh/images/gcsv2json_export_02.jpg)

3. Copy the link
![Copy the link](https://gcsv2json.now.sh/images/gcsv2json_export_04.jpg)

4. Use the link as a parameter to the gcsv2json API (see How to use the gcsv2json REST API)
![Use the link with the gcsv2json REST API](https://gcsv2json.now.sh/images/gcsv2json_export_05.jpg)

## How to use the gcsv2json REST API?

The REST API can be used in two ways:

* with query parameter
in order to pass the Google link as an URL parameter, it needs to be encoded using [encodeURIComponent](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent)


* request with data in body


## How does gcsv2json work?
