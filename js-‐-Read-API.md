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

```js
// Dados que serão enviados
const dadosAtualizacao = {
    id: 123,
    nome: "Novo Nome",
    email: "novo@email.com",
    idade: 30
};

// Configuração do fetch para PUT
const atualizarDados = async () => {
    try {
        const response = await fetch('https://api.exemplo.com/usuarios/123', {
            method: 'PUT', // Método HTTP
            headers: {
                'Content-Type': 'application/json',
                'Authorization': 'Bearer seu-token-aqui' // Se necessário
            },
            body: JSON.stringify(dadosAtualizacao) // Converte objeto para JSON
        });
        
        if (!response.ok) {
            throw new Error(`Erro HTTP: ${response.status}`);
        }
        
        const dadosResposta = await response.json();
        console.log('Dados atualizados:', dadosResposta);
        
    } catch (erro) {
        console.error('Erro ao atualizar:', erro);
    }
};

// Executar
atualizarDados();
```



