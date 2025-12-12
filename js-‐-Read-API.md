# Read API
For get data from an API we use the next code

```js

const readAPI = async () => {
      let strHtml = ``
      //alert("aaaa")
      const response = await fetch("https://turma12r.alunos.esmonserrate.org/fct/public/api/professores")
      const lv = await response.json()
      for (const artigo of lv) {
        strHtml += `
                ${artigo.Nome}
                   `
      }
      document.getElementById("nomeProfessor").innerHTML = strHtml;
      }
      atualizarCarros();
```
