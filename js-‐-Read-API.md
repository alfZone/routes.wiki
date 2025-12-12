# Read API
To get data from an API, use the following code

```js

//Asyncronous function (wait for the endPoint api anwser)
const readAPI = async () => {
      let strHtml = ``
      const response = await fetch("API_ENDPOINT_URL")
      const dataArray= await response.json()
      for (const dataRecord of dataArray) {
        strHtml += `
                ${dataRecord.field1} - ${dataRecord.field2}
                   `
      }
      document.getElementById("targetElement").innerHTML = strHtml;
}
// function call
readAPI ();
```

Explanation:
- `response` is a json string returned from the endPoint
- `dataArray` is an array created from the parsed json
- `dataRecord` is an element of the array containing several fields


