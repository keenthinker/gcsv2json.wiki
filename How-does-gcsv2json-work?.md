The REST API is a **F**unction **A**s **A** **S**ervice hosted on [vercel.com (formerly now)](https://vercel.com/).

The function 

* downloads the CSV table
* parses it to array of arrays using [Ben Nadels CSV parser](https://www.bennadel.com/blog/1504-ask-ben-parsing-csv-strings-with-javascript-exec-regular-expression-command.htm)
* converts the array(s) to a JSON structure
* serves the JSON to the consumer
