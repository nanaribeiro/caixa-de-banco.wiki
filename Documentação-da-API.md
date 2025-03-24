# Rest API
A API Caixa de Banco, permite a criação, listagem e inativação de contas bancárias e transferência entre contas.
## CreateBankAccount
**Objetivo**: Criação de conta bancária informando o nome e documento da pessoa.

**Requisição**:

A requisição é feita pelo JSON:

`{
  "name": "string",
  "document": "string"
}`

Campo - Tipo - Descrição

Name - string - Nome de quem está abrindo a conta bancária 

Document - string - Número do documente de quem está abrindo a conta

**Validações**: 

Tanto o nome quanto o documento são obrigatórios.

 O documento tem o limite de 14 caracteres e o nome é limitado no banco de dados com 100 caracteres. 

Caso seja necessário aumentar o limite entre em contato.

Caso já exista uma conta cadastrada para o documento informado, a conta não será criada.

**Retorno**:

`{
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
}`

**Retorno 201 - Criada**

**Campo - Tipo - Descrição**

id - Guid - Identificador único na tabela de contas

name - string - Nome de quem pertence a conta

document - string - Documento da pessoa a qual pertence a conta

accountNumber - int - Número da conta que foi gerado

balance - decimal - Valor inicial da conta (Toda conta inicia com 1000 de bônus)

openedAt - DateTime - Data e hora de criação da conta

status - bool - Indica o status da conta (false - Inativa, true - ativa)

accountHistories - object - Histórico da conta

transactionHistories - object - Histórico das transações da conta

message - string - Mensagem de retorno do sistema

**Retorno 400 ou 500**

`{
  "data": null,
  "message": "Já existe uma conta para o documento informado!"
}`

data - object - Dados referentes ao erro

message - string - Mensagem explicando o problema

