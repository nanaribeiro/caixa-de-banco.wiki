# Caixa de Banco API

A API Caixa de Banco permite a criação, listagem, inativação de contas bancárias e transferência entre contas.

## Endpoints

### CreateBankAccount - POST

**Objetivo**: Criação de conta bancária informando o nome e documento da pessoa.

**Requisição**:
```json
{
  "name": "string",
  "document": "string"
}
```

**Campos**:

| Campo    | Tipo   | Descrição                                    |
|----------|--------|----------------------------------------------|
| Name     | string | Nome de quem está abrindo a conta bancária   |
| Document | string | Número do documento de quem está abrindo a conta |

**Validações**:
- Tanto o nome quanto o documento são obrigatórios.
- O documento tem o limite de 14 caracteres.
- O nome é limitado no banco de dados com 100 caracteres.

Caso seja necessário aumentar o limite, entre em contato. Caso já exista uma conta cadastrada para o documento informado, a conta não será criada.

**Retorno**:
```json
{
  "data": {
    "id": "1a0bce9a-81aa-4e37-525e-08dd6b084b24",
    "name": "string",
    "document": "ddd",
    "accountNumber": 6,
    "balance": 1000,
    "openedAt": "2025-03-24T19:32:52.04",
    "status": true,
    "accountHistories": [],
    "transactionHistories": []
  },
  "message": "Conta criada com sucesso!"
}
```

**Campos de Retorno**:

| Campo               | Tipo     | Descrição                                   |
|---------------------|----------|---------------------------------------------|
| id                  | Guid     | Identificador único na tabela de contas     |
| name                | string   | Nome de quem pertence a conta               |
| document            | string   | Documento da pessoa a qual pertence a conta |
| accountNumber       | int      | Número da conta que foi gerado              |
| balance             | decimal  | Valor inicial da conta (Toda conta inicia com 1000 de bônus) |
| openedAt            | DateTime | Data e hora de criação da conta             |
| status              | bool     | Indica o status da conta (false - Inativa, true - ativa) |
| accountHistories    | object   | Histórico da conta                          |
| transactionHistories| object   | Histórico das transações da conta           |
| message             | string   | Mensagem de retorno do sistema              |

**Retorno 400 ou 500**:
```json
{
  "data": null,
  "message": "Já existe uma conta para o documento informado!"
}
```

### DeactivateBankAccount - PATCH

**Objetivo**: Desativar uma conta bancária. A desativação é gravada na tabela de histórico da conta para conferência juntamente com o nome do usuário que solicitou a desativação.

**Requisição**:
A requisição é feita por query parameter (colocando o ? após a url e o nome do parâmetro = valor). O valor a ser informado é a string `document`, referente ao documento do dono da conta.

Exemplo: `https://localhost:8000/deactivatebankaccount?document=96258946402`

**Validações**:
Caso a conta já estiver desativada, é retornado o código 400 com a informação de que já está desativada.

**Retorno**:
```json
{
  "data": null,
  "message": "Conta inativada com sucesso!"
}
```

| Campo   | Tipo   | Descrição                                              |
|---------|--------|--------------------------------------------------------|
| data    | object | Sempre vazio nesse endpoint                            |
| message | string | Mensagem indicando que a conta foi inativada caso status 200, senão indica o problema |

### GetAccount - GET

**Objetivo**: Retornar a lista das contas filtradas ou não. As contas podem ser filtradas por nome ou documento, ou pelos dois, ou simplesmente listar todas as contas ao não informar filtro.

**Requisição**:
A requisição é feita por query parameter. Exemplos válidos:

- `https://localhost:8000/getaccount`
- `https://localhost:8000/getaccount?document=96258946402`
- `https://localhost:8000/getaccount?name=maria`
- `https://localhost:8000/getaccount?name=maria?document=96258946402`

**Retorno**:
```json
{
  "currentPage": 1,
  "totalPages": 1,
  "pageSize": 25,
  "totalCount": 3,
  "data": [
    {
      "name": "Luzia Stefany Elza Gonçalves",
      "document": "96258946402",
      "balance": 1000,
      "openedAt": "2025-03-23T01:33:39.2166667",
      "status": false
    },
    {
      "name": "string",
      "document": "string",
      "balance": 1000,
      "openedAt": "2025-03-24T19:15:52.2833333",
      "status": true
    },
    {
      "name": "string",
      "document": "ddd",
      "balance": 1000,
      "openedAt": "2025-03-24T19:32:52.04",
      "status": false
    }
  ],
  "message": null
}
```

### TransferTransaction - POST

**Objetivo**: Realizar transferência de valores entre contas. Ao fazer uma transferência é feita a gravação na tabela de histórico de transações.

**Requisição**:
```json
{
  "originAccountNumber": "string",
  "destinationAccountNumber": "string",
  "value": 0
}
```

**Campos**:

| Campo                   | Tipo    | Descrição                        |
|-------------------------|---------|----------------------------------|
| originAccountNumber     | string  | Número da conta de origem        |
| destinationAccountNumber| string  | Número da conta de destino       |
| value                   | decimal | Valor da transferência           |

**Validações**:
- Caso a conta de origem ou de destino não exista, é retornado o código 404 informando que a conta não foi encontrada.
- Caso a conta de destino ou origem esteja desativada, é retornado o código 400 informando que a conta está desativada.
- Caso o saldo da conta de origem seja menor do que o valor da transferência, é retornado o código 400 informando que o saldo é insuficiente.

**Retorno**:
```json
{
  "data": null,
  "message": "Transferência feita com sucesso!"
}
```

| Campo   | Tipo   | Descrição                                      |
|---------|--------|------------------------------------------------|
| data    | object | Como não tem dados a retornar, será nulo o valor|
| message | string | Resposta do processamento, se deu tudo certo, ou se aconteceu algum erro. |