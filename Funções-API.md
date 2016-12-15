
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
  - Quando este valor for 0 ou estiver ausente retornará vagas em todas as funções.
- idCidade: Inteiro
  - Quando este valor for 0 ou estiver ausente retornará vagas em todas as cidades.
- num: Inteiro
- tipoOrdenacao: 1 ou 2;

  * 1 - Ultimas vagas
  * 2 - Maior remuneração
  * Quando ausente recebe valor 1 por padrão.
Exemplo de retorno

```json
{
  "error": 0,
  "vagas": [
  {
    "id": 2817065,
    "titulo": "Vaga de emprego para Professor de Matemática de Ensino Médio em Barbacena / MG",
    "descricao": "Professor de matemática formado, com experiência comprovada e disponibilidade de horários.",
    "cidade": "Barbacena - MG",
    "funcao": "Professor de Matemática de Ensino Médio",
    "salario": null,
    "empresa": null,
    "url_sine": "http://www.sine.com.br/vagas-empregos-em-barbacena-mg/professor-de-matematica-de-ensino-medio/2817065"
  },
  {
    "id": 2814182,
    "titulo": "Vaga de emprego para Professor de Matemática de Ensino Médio em Barbacena / MG",
    "descricao": "Professor de matemática com graduação na área, com disponibilidade no período da tarde e com experiência com ensino fundamental e médio.",
    "cidade": "Barbacena - MG",
    "funcao": "Professor de Matemática de Ensino Médio",
    "salario": null,
    "empresa": null,
    "url_sine": "http://www.sine.com.br/vagas-empregos-em-barbacena-mg/professor-de-matematica-de-ensino-medio/2814182"
  },
  {
    "id": 2877184,
    "titulo": "Vaga de emprego para Professor de Matemática em Barbacena / MG",
    "descricao": "Elaboração de aulas significativas e de avaliações contextualizadas. Elaboração de planejamentos, material didático e processo de avaliação escolar. \n...",
    "cidade": "Barbacena - MG",
    "funcao": "Professor de Matemática",
    "salario": null,
    "empresa": null,
    "url_sine": "http://www.sine.com.br/vagas-empregos-em-barbacena-mg/professor-de-matematica/2877184"
  },
  {
    "id": 2817869,
    "titulo": "Vaga de emprego para Professor de Matemática em Barbacena / MG",
    "descricao": "Aulas de reforço para alunos do ensino médio / fundamental. Pagamento proporcional à hora/aula             ministrada.",
    "cidade": "Barbacena - MG",
    "funcao": "Professor de Matemática",
    "salario": "R$ 960,00",
    "empresa": null,
    "url_sine": "http://www.sine.com.br/vagas-empregos-em-barbacena-mg/professor-de-matematica/2817869"
  }
]
```

## Obter média salarial
Retorna a média salarial da função.

`GET: /media-salarial?idfuncao={idfuncao}`

- idfuncao : Inteiro

``` json
{
  "error": 0,
  "media_salarial": {
    "nome_funcao": "Vendedor",
    "descricao_funcao": "Vender produtos, auxiliando os clientes na escolha, prestando informações sobre preços...",
    "detalhes_funcao": {
      "salarios": {
        "pequena_empresa":{
          "trainee": 1166.27,
          "junior": 1341.21,
          "pleno": 1542.39,
          "senior": 1773.75,
          "master": 2039.81
        },
        "media_empresa":{
          "trainee": 1399.52,
          "junior": 1609.45,
          "pleno": 1850.87,
          "senior": 2128.5,
          "master": 2447.78
        },
        "grande_empresa":{
          "trainee": 1679.43,
          "junior": 1931.34,
          "pleno": 2221.04,
          "senior": 2554.2,
          "master": 2937.33
        }
      }
    }
  }
}
```