# Read API
For get data from an API we use the next code

```js

//Asyncronous function (wait for the endPoint api anwser)
const readAPI = async () => {
      let strHtml = ``
      const response = await fetch("endPoint_API_PATH")
      const dataArray= await response.json()
      for (const dataRecord of dataArray) {
        strHtml += `
                ${dataRecord.field1} - ${dataRecord.field2}
                   `
      }
      document.getElementById("PlaceToChange").innerHTML = strHtml;
}
// function call
readAPI ();
```
response is an json string that is returned from the endPoint
dataArray is an array createded from the json
dataRecord is an element of the array with several fields


