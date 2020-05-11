# Welcome to the Google Spreadsheet CSV to JSON (gcsv2json) documentation!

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

* **with query parameter**

In order to pass the Google link as URL query parameter, the link needs to be encoded using [encodeURIComponent](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent)

Calling [the translations example spreadsheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vRz58LmAPaCFKsMBRKZH30el7acWcSh8M7XROiNtoRfOMMWHb4bt6eQLjf9F8TF3ayV-tD2hIfrZZyJ/pub?gid=0&single=true&output=csv) with curl (or in a browser) looks like this: 
```
curl https://gcsv2json.now.sh/api/?csv=https%3A%2F%2Fdocs.google.com%2Fspreadsheets%2Fd%2Fe%2F2PACX-1vRz58LmAPaCFKsMBRKZH30el7acWcSh8M7XROiNtoRfOMMWHb4bt6eQLjf9F8TF3ayV-tD2hIfrZZyJ%2Fpub%3Fgid%3D0%26single%3Dtrue%26output%3Dcsv
```
Using JavaScript

```javascript
csv = 'https://docs.google.com/spreadsheets/d/e/2PACX-1vSMtzdDStex7LdeOQVEDXwYYK6X-y2RESCfo0OaNy6KdchNeSuzDF3eUDIDbk-u_L-YWaVtxQ1bUACa/pub?gid=1200614530&single=true&output=csv';
fetch("https://gcsv2json.now.sh/api/?csv=" + encodeURIComponent(csv))
.then(response => response.json())
.then(data => $('#output').text(JSON.stringify(data, null, 2)));
```

* **request with data in body**

Using JavaScript:

```javascript
 let data = {
        "csv": "https://docs.google.com/spreadsheets/d/e/2PACX-1vSMtzdDStex7LdeOQVEDXwYYK6X-y2RESCfo0OaNy6KdchNeSuzDF3eUDIDbk-u_L-YWaVtxQ1bUACa/pub?gid=1200614530&single=true&output=csv"
    };

    fetch("https://gcsv2json.now.sh/api", {
        method: 'POST',
        mode: 'cors', 
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify(data) 
    })
    .then(response => response.json())
    .then(data => console.log(data));
```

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
