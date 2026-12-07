# Evidências de Testes CRUD e Idempotência

- **Autor:** Estudante B (EricsonDaniel1313), Engenheiro de Testes CRUD
- **API testada:** JSONPlaceholder (https://jsonplaceholder.typicode.com)
- **Ferramenta:** curl no Git Bash
- **Data dos testes:** 07/12/2026

## 1. Resumo dos testes

| # | Método | Endpoint | Código | Resultado |
|---|--------|----------|--------|-----------|
| 1 | POST | /posts | 201 Created | Novo recurso devolvido com id 101 |
| 2 | PUT | /posts/1 | 200 OK | Recurso substituído por completo |
| 3 | PATCH | /posts/1 | 200 OK | Apenas o título foi alterado |
| 4 | DELETE | /posts/1 | 200 OK | Corpo de resposta vazio ({}) |
| 5 | POST (JSON inválido) | /posts | 500 | Erro de parsing no servidor |

## 2. Exemplos de requisição e resposta

### 2.1 POST: criar recurso

**Pedido** (cabeçalho Content-Type: application/json):

```json
{
  "title": "Aviso Académico - Programação VI",
  "body": "Entrega da Ficha Prática 2 até sexta-feira.",
  "userId": 1
}
```

**Resposta:** `201 Created`

```json
{
  "title": "Aviso Académico - Programação VI",
  "body": "Entrega da Ficha Prática 2 até sexta-feira.",
  "userId": 1,
  "id": 101
}
```

O servidor atribuiu o `id` 101 ao novo recurso. Nota: no terminal os acentos apareceram deformados por causa da codificação do terminal, mas o pedido foi enviado corretamente.

### 2.2 PUT: substituição completa

**Pedido** para /posts/1, com todos os campos:

```json
{
  "id": 1,
  "title": "Título completo",
  "body": "Corpo completo substituído.",
  "userId": 1
}
```

**Resposta:** `200 OK`, devolvendo o recurso com os quatro campos enviados.

### 2.3 PATCH: atualização parcial

**Pedido** para /posts/1, só com o campo a alterar:

```json
{ "title": "Título Actualizado" }
```

**Resposta:** `200 OK`. O título mudou, mas o campo `body` manteve o texto original ("quia et suscipit..."), porque o PATCH não toca nos campos que não são enviados.

### 2.4 DELETE: eliminação

**Pedido:** DELETE /posts/1, sem corpo.

**Resposta:** `200 OK` com corpo `{}`. A teoria refere 204 No Content como resposta típica; 200 com corpo vazio também é válido.

### 2.5 JSON inválido

**Pedido:** POST /posts com o corpo `{'title': 'Teste'}` (aspas simples, que o JSON não permite).

**Resposta:** `500`, com a mensagem `SyntaxError: Expected property name or '}' in JSON at position 1`.

O erro aponta para a posição 1, exatamente onde está a primeira aspa simples. O servidor não conseguiu fazer o parsing (JSON.parse) e não tratou a exceção. O código mais correto seria **400 Bad Request**, pois o erro é do cliente. O 500 mostra que este servidor devolveu um erro interno em vez de rejeitar o pedido como inválido.

## 3. Análise de idempotência

Um método é idempotente quando repetir o mesmo pedido várias vezes produz o mesmo efeito final no servidor.

### POST (não idempotente)

Em teoria, cada POST cria um novo recurso. Enviar o mesmo POST duas vezes cria dois registos duplicados, com ids diferentes (por exemplo 101 e 102).

**No nosso teste:** enviámos dois POST ao mesmo endpoint e ambos devolveram `201` com `id: 101`. Isto **não** contradiz a teoria: o JSONPlaceholder é uma API de testes que apenas simula a criação, não grava nada, e por isso atribui sempre o mesmo id. Numa API real, o segundo pedido criaria um segundo registo. Os dois pedidos tinham o mesmo conteúdo, exceto os acentos.

### PUT (idempotente)

O PUT substitui o recurso indicado pela URL. Repetir o pedido deixa o recurso no mesmo estado final.

**No nosso teste:** dois PUT a /posts/1 devolveram ambos `200 OK` com `id: 1`, sem criar nenhum recurso novo. O recurso continuou a ser o mesmo.

### Conclusão

| Método | Idempotente? | Razão |
|--------|--------------|-------|
| POST | Não | Cada pedido pode criar um novo registo |
| PUT | Sim | Substitui sempre o mesmo recurso pelo mesmo conteúdo |
| PATCH | Depende | Depende da implementação |
| DELETE | Sim | Depois de eliminado, eliminar de novo não altera o estado |

## 4. Observação final

Todas as alterações feitas (POST, PUT, PATCH, DELETE) são simuladas pelo JSONPlaceholder e não ficam guardadas. Um GET posterior devolve sempre os dados originais.
