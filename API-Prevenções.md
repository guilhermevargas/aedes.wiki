#### `POST /prevencoes/sincronizar`

Sincroniza as prevencoes efetuadas com o servidor

Reponse Status:
 412, "Precondition Failed" - Não é possível sincronizar prevenção duplicada.
 201, "Created" - Prenção foi sincronizada com sucesso.

```
{
  "codigoCelular": "#123",
  "foco": {
    "id": 1
  },
  "endereco": {
    "bairro": "Jardim Quietude",
    "cidade": "Praia Grande",
    "estado": "São Paulo"
  },
  "dataCriacao": "123123222222",
  "dataPrazo": "123123222222",
  "dataEfetuada": "123123222222"
}
```

***

#### `GET /prevencoes/mes`

Calcula e lista os percentuais de prevenções nos meses do ano

```
[
  {
   "chave": 0,
   "descricao": "Janeiro",
   "emDia": 66.67,
   "atrasada": 33.33
  }
]
```

***

#### `GET /prevencoes/estado`

Calcula e lista os percentuais de prevenções por estado

```
[
  {
   "chave": "São Paulo",
   "descricao": "São Paulo",
   "emDia": 66.67,
   "atrasada": 33.33
  }
]