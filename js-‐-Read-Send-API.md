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

# Send Data

## UPDATE

The following script show how to send data for updating using JSON and the PUT method:

```js
// exemple of fetch using PUT
      const updateData = async () => {
        try {
          // The data to send
          const dataSend= {
            Processo: document.getElementById("processo").value,
            Nome: document.getElementById("nome").value,
            Email: document.getElementById("email").value,
            Telefone: document.getElementById("telefone").value,
          };

          //console.log(JSON.stringify(dataSend));

          const response = await fetch("endPoint_API_to_update", {
            method: "PUT", // Método HTTP
            headers: {
              "Content-Type": "application/json",
              Authorization: "Bearer your-token", // if necessary
            },
            body: JSON.stringify(dataSend), // Convert data to JSON
          });

          if (!response.ok) {
            throw new Error(`Erro HTTP: ${response.status}`);
          }

          const dadosResposta = await response.json();
          console.log("Data updated:", dadosResposta);
        } catch (erro) {
          console.error("Error updating data:", erro);
        }
      };
```


## POST

```
// exemple of fetch using PUT
      const sendData = async (gmail) => {
        try {
          // The data to send
          const dataSend = {
            Nome: document.getElementById("nome").value,
            Email: document.getElementById("email").value,
            Passw: document.getElementById("password").value,
            Gmail: gmail,
          };

          console.log(JSON.stringify(dataSend));

          str = "Nome=" + document.getElementById("nome").value + "&Email=" + document.getElementById("email").value + "&Passw=" + document.getElementById("password").value + "&Gmail=" + gmail;

          console.log(str);

          const response = await fetch("/alf/caderneta/public/api/utilizadores", {
            method: "POST", // Método HTTP
            headers: {
              "Content-Type": "application/x-www-form-urlencoded",
              Authorization: "Bearer your-token", // if necessary
            },
            //body: JSON.stringify(dataSend), // Convert data to JSON
            body: str,
          });

          if (!response.ok) {
            throw new Error(`Erro HTTP: ${response.status}`);
          }

          const dadosResposta = await response.json();
          console.log("Data updated:", dadosResposta);
        } catch (erro) {
          console.error("Error updating data:", erro);
        }
      };
```