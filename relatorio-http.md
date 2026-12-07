# Relatório de Análise do Protocolo HTTP

- **Autor:** Estudante A (220565EricsonDaniel), Analista de Protocolo HTTP
- **API testada:** JSONPlaceholder (https://jsonplaceholder.typicode.com)
- **Ferramenta:** curl no Git Bash
- **Data dos testes:** 07/12/2026

## 1. Pedidos realizados

| # | Método | URL | Código de estado | Observação |
|---|--------|-----|------------------|------------|
| 1 | GET | /users | 200 OK | Lista de utilizadores em JSON; resposta enviada em partes (Transfer-Encoding: chunked) |
| 2 | GET | /users/1 | 200 OK | Um só utilizador; Content-Length: 509 bytes |
| 3 | HEAD | /users/1 | 200 OK | Devolve apenas os cabeçalhos, sem corpo |
| 4 | GET | /users/9999 | 404 Not Found | Recurso inexistente; corpo com 2 bytes ({}) |

## 2. Cabeçalhos HTTP analisados

**Content-Type: application/json; charset=utf-8**
Informa o cliente de que o corpo da resposta está em formato JSON, codificado em UTF-8. Sem este cabeçalho, o cliente não saberia como interpretar os dados recebidos.

**Cache-Control: max-age=43200**
Indica que a resposta pode ser guardada em cache durante 43 200 segundos (12 horas) sem nova consulta ao servidor. Reduz a latência e a carga no servidor, o que corresponde ao princípio de Cache da arquitetura REST.

**Outros cabeçalhos observados:** Content-Length (tamanho do corpo em bytes) e ETag (identificador da versão do recurso, útil para validar a cache).

## 3. Códigos de estado

- **200 OK:** o pedido foi processado com sucesso (pedidos 1, 2 e 3).
- **404 Not Found:** o recurso pedido (/users/9999) não existe no servidor. É um erro do cliente (família 4xx).

## 4. Observações

- O HEAD devolve os mesmos cabeçalhos e o mesmo código que o GET, mas sem corpo. Serve para verificar se um recurso existe ou qual o seu tamanho sem o descarregar.
- Mesmo no erro 404, o servidor responde em JSON (corpo vazio {}) e não com uma página HTML.
- Nos cabeçalhos aparece cf-cache-status: HIT e Server: cloudflare, o que mostra que a resposta foi servida por um intermediário (CDN) e não diretamente pelo servidor final. É um exemplo da restrição REST de sistema em camadas.

## 5. Questões de reflexão

**1. Porque motivo, apesar de enviarmos pedidos POST, PUT e DELETE com sucesso para o JSONPlaceholder, uma consulta GET subsequente não apresenta os dados alterados?**

O JSONPlaceholder é uma API de testes que apenas simula as operações. Responde como se o recurso tivesse sido criado, alterado ou eliminado (por exemplo, com 201 Created), mas não grava nada na sua base de dados, que é pública e partilhada por muitos utilizadores. Por isso um GET posterior devolve sempre os dados originais.

**2. Que restrição da arquitetura REST garante que o servidor não precisa de memorizar o pedido anterior?**

A restrição **sem estado (stateless)**. Cada pedido deve conter toda a informação necessária para ser processado, e o servidor não guarda o contexto da sessão entre pedidos. Assim, o servidor trata cada pedido de forma independente, o que facilita a escalabilidade e a recuperação de falhas.
