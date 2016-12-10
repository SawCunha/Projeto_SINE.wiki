
## Obter uma vaga
Pega todas as informações referente a uma vaga criada no [site](http://sine.com.br).

` GET: /vaga/{cidade}-{estado}/{cargo}/{id} `

- Cidade: String
- Estado: String
- Cargo: String
- ID: Inteiro

Exemplo de retorno.
```json
{
  "id": "2817065",
  "titulo": "Vaga para Professor de Matemática de Ensino Médio (1 Vaga) - Publicada há mais de 1 mês",
  "telefone": "(32) 991196742",
  "descricao": "Professor de matemática formado, com experiência comprovada e disponibilidade de horários.",
  "cidade": "Barbacena / MG",
  "funcao": "professor-de-matematica-de-ensino-medio",
  "salario": "A combinar",
  "empresa": "(confidencial)",
  "url_sine": "http://www.sine.com.br/vagas-empregos-em-barbacena-mg/professor-de-matematica-de-ensino-medio/2817065"
}
```

## Obter uma função
Obtém a ID da função desejada.

`GET: http://localhost:10555/idfuncao/{funcao}`

- Funcao: String

Exemplo de retorno
```json
{
"error": 0,
"funcoes": [
  {
    "id": 9551,
    "descricao": "Vendedor Externo"
  },
  {
    "id": 8291,
    "descricao": "Cobrador Externo"
  },
  {
    "id": 8942,
    "descricao": "Localizador Externo"
  },
  {
    "id": 6366,
    "descricao": "Recuperador Externo"
  }
]
}

```

## Obter uma cidade
Obtem a ID da cidade desejada.

`GET: /idcidade/{cidade}`
  
- Cidade: String

```json
{
"error": 0,
"cidades": [
  {
    "id": "1406",
    "descricao": "Barbacena / MG"
  },
  {
    "id": "9183",
    "descricao": "Barbada / CE"
  },
  {
    "id": "642",
    "descricao": "Barbalha / CE"
  },
  {
    "id": "4786",
    "descricao": "Águas de Santa Bárbara / SP"
  },
  {
    "id": "3433",
    "descricao": "Nova Santa Bárbara / PR"
  },
  { 
    "id": "9636",
    "descricao": "Santa Bárbara / PR"
  }
]
}
```
## Listagem de vagas
Retorna uma lista de vagas por Função e Cidade. 

`GET: vagas?idfuncao={idFuncao}&idcidade={idCidade}&numPagina={num}&tipoOrdenacao={1,2}`

- idFuncao: Inteiro
  - Quando este valor for 0 ou estiver ausente ele será ignorado e buscará vagas em todas as funções.
- idCidade: Inteiro
  - Quando este valor for 0 ou estiver ausente ele será ignorado e buscará vagas em todas as cidades.
- num: Inteiro
- tipoOrdenacao: 1 ou 2;
  * 1 - Ultimas vagas
  * 2 - Maior remuneração









