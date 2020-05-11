# Welcome to the Google Spreadsheet CSV to JSON (gcsv2json) documentation!

## What is gcsv2json?

[Google CSV to JSON converter (https://gcsv2json.now.sh/)](https://gcsv2json.now.sh/) is a REST API, that converts a single Google Spreadsheet published to the web in CSV format to JSON format.

1. [How to publish Google Spreadsheet to CSV](https://github.com/keenthinker/gcsv2json/wiki/How-to-publish-a-Google-Sheet-to-CSV%3F)
2. [How to use the gcsv2json REST API](https://github.com/keenthinker/gcsv2json/wiki/How-to-use-the-gcsv2json-REST-API%3F)
3. [How does gcsv2json work](https://github.com/keenthinker/gcsv2json/wiki/How-does-gcsv2json-work%3F)
4. [Is it used in production](https://github.com/keenthinker/gcsv2json/wiki/Is-it-used-in-production%3F)


## How does gcsv2json work?

The REST API is a **F**unction **A**s **A** **S**ervice hosted on [vercel.com (formerly now)](https://vercel.com/).

The function 

* downloads the CSV table
* parses it to array of arrays using [Ben Nadels CSV parser](https://www.bennadel.com/blog/1504-ask-ben-parsing-csv-strings-with-javascript-exec-regular-expression-command.htm)
* converts the array(s) to a JSON structure
* serves the JSON to the consumer

## Is it used in production?

Yes! 😃  
 
* [https://keenthinker.com/100daysoftechstartup](https://keenthinker.com/100daysoftechstartup)
* at the live demo page [https://gcsv2json.now.sh/livedemo.html](https://gcsv2json.now.sh/livedemo.html)
