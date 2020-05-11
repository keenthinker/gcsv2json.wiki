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
.then(data => console.log(JSON.stringify(data, null, 2));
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
