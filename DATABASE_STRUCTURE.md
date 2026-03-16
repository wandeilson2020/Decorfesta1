# Estrutura do Banco de Dados - FestaDecore

Este documento descreve a estrutura completa do banco de dados do aplicativo FestaDecore.

## Visão Geral

O aplicativo utiliza o **Supabase KV Store** para armazenar dados de forma organizada com prefixos. Os dados são organizados em diferentes "tabelas" virtuais usando prefixos de chaves.

---

## 📋 TABELAS E ESTRUTURA DE CAMPOS

### 1. **CLIENTES** (`client:{userId}`)

Armazena informações dos usuários clientes.

**Chave:** `client:{userId}`

**Campos:**
- `id` (string) - ID único do usuário (UUID)
- `email` (string) - E-mail do cliente
- `name` (string) - Nome completo
- `phone` (string) - Telefone de contato
- `role` (string) - Sempre "client"
- `createdAt` (timestamp) - Data de criação da conta

**Exemplo:**
```json
{
  "id": "abc123-def456-ghi789",
  "email": "maria@email.com",
  "name": "Maria Silva",
  "phone": "(11) 98765-4321",
  "role": "client",
  "createdAt": "2026-03-16T10:00:00Z"
}
```

---

### 2. **DECORADORES** (`decorator:{userId}`)

Armazena informações dos profissionais decoradores.

**Chave:** `decorator:{userId}`

**Campos:**
- `id` (string) - ID único do decorador (UUID)
- `email` (string) - E-mail profissional
- `name` (string) - Nome completo
- `phone` (string) - Telefone de contato
- `role` (string) - Sempre "decorator"
- `cities` (array de strings) - Lista de cidades atendidas
- `bio` (string) - Descrição profissional
- `portfolio` (array de strings) - URLs das fotos de trabalhos anteriores
- `rating` (number) - Avaliação média (0-5)
- `reviewCount` (number) - Quantidade de avaliações recebidas
- `createdAt` (timestamp) - Data de criação da conta

**Exemplo:**
```json
{
  "id": "xyz789-abc123-def456",
  "email": "joao@decorador.com",
  "name": "João Santos",
  "phone": "(11) 91234-5678",
  "role": "decorator",
  "cities": ["São Paulo", "Campinas", "Santos"],
  "bio": "Decorador especializado em festas infantis com 10 anos de experiência",
  "portfolio": [
    "https://storage.url/foto1.jpg",
    "https://storage.url/foto2.jpg"
  ],
  "rating": 4.8,
  "reviewCount": 25,
  "createdAt": "2026-02-10T08:00:00Z"
}
```

---

### 3. **PEDIDOS** (`order:{orderId}`)

Armazena os pedidos de decoração criados pelos clientes.

**Chave:** `order:{orderId}`

**Campos:**
- `id` (string) - ID único do pedido (UUID)
- `clientId` (string) - ID do cliente que criou o pedido
- `city` (string) - Cidade do evento
- `partyType` (string) - Tipo de festa (ex: "Aniversário Infantil")
- `eventDate` (string) - Data do evento (ISO 8601)
- `budget` (number) - Orçamento disponível em reais
- `description` (string) - Descrição detalhada do pedido
- `referencePhotos` (array de strings) - URLs das fotos de referência
- `status` (string) - Status do pedido: "pending", "in_progress", "completed", "cancelled"
- `acceptedProposalId` (string, opcional) - ID da proposta aceita
- `decoratorId` (string, opcional) - ID do decorador contratado
- `paymentId` (string, opcional) - ID do pagamento realizado
- `createdAt` (timestamp) - Data de criação do pedido

**Exemplo:**
```json
{
  "id": "order-123-456",
  "clientId": "abc123-def456-ghi789",
  "city": "São Paulo",
  "partyType": "Aniversário Infantil",
  "eventDate": "2026-05-20T14:00:00Z",
  "budget": 5000,
  "description": "Festa tema unicórnio, 50 convidados, cores rosa e roxo",
  "referencePhotos": [
    "https://storage.url/ref1.jpg",
    "https://storage.url/ref2.jpg"
  ],
  "status": "pending",
  "createdAt": "2026-03-16T11:00:00Z"
}
```

---

### 4. **PROPOSTAS** (`proposal:{proposalId}`)

Armazena as propostas enviadas pelos decoradores.

**Chave:** `proposal:{proposalId}`

**Campos:**
- `id` (string) - ID único da proposta (UUID)
- `orderId` (string) - ID do pedido relacionado
- `decoratorId` (string) - ID do decorador que enviou
- `price` (number) - Valor cobrado em reais
- `description` (string) - Descrição detalhada da proposta
- `estimatedDays` (number) - Prazo estimado em dias
- `status` (string) - Status: "pending", "accepted", "rejected"
- `createdAt` (timestamp) - Data de envio da proposta

**Exemplo:**
```json
{
  "id": "prop-789-012",
  "orderId": "order-123-456",
  "decoratorId": "xyz789-abc123-def456",
  "price": 4800,
  "description": "Inclui: painel temático, balões, centro de mesa, toalhas personalizadas, montagem e desmontagem",
  "estimatedDays": 7,
  "status": "accepted",
  "createdAt": "2026-03-16T15:30:00Z"
}
```

---

### 5. **MENSAGENS DE CHAT** (`message:{messageId}`)

Armazena as mensagens trocadas entre cliente e decorador.

**Chave:** `message:{messageId}`

**Campos:**
- `id` (string) - ID único da mensagem (UUID)
- `orderId` (string) - ID do pedido relacionado
- `senderId` (string) - ID do usuário que enviou
- `recipientId` (string) - ID do usuário que recebe
- `content` (string) - Conteúdo da mensagem
- `read` (boolean) - Se a mensagem foi lida
- `createdAt` (timestamp) - Data/hora do envio

**Exemplo:**
```json
{
  "id": "msg-345-678",
  "orderId": "order-123-456",
  "senderId": "abc123-def456-ghi789",
  "recipientId": "xyz789-abc123-def456",
  "content": "Olá! Podemos trocar o rosa por lilás?",
  "read": false,
  "createdAt": "2026-03-16T16:00:00Z"
}
```

---

### 6. **PAGAMENTOS** (`payment:{paymentId}`)

Armazena informações sobre pagamentos realizados.

**Chave:** `payment:{paymentId}`

**Campos:**
- `id` (string) - ID único do pagamento (UUID)
- `orderId` (string) - ID do pedido relacionado
- `clientId` (string) - ID do cliente que pagou
- `amount` (number) - Valor pago em reais
- `paymentMethod` (string) - Método: "credit_card", "debit_card", "pix", "boleto"
- `status` (string) - Status: "completed", "pending", "failed"
- `createdAt` (timestamp) - Data do pagamento

**Exemplo:**
```json
{
  "id": "pay-901-234",
  "orderId": "order-123-456",
  "clientId": "abc123-def456-ghi789",
  "amount": 4800,
  "paymentMethod": "pix",
  "status": "completed",
  "createdAt": "2026-05-21T10:00:00Z"
}
```

---

### 7. **AVALIAÇÕES** (`review:{reviewId}`)

Armazena as avaliações feitas pelos clientes sobre os decoradores.

**Chave:** `review:{reviewId}`

**Campos:**
- `id` (string) - ID único da avaliação (UUID)
- `orderId` (string) - ID do pedido relacionado
- `clientId` (string) - ID do cliente que avaliou
- `decoratorId` (string) - ID do decorador avaliado
- `rating` (number) - Nota de 1 a 5
- `comment` (string) - Comentário escrito
- `createdAt` (timestamp) - Data da avaliação

**Exemplo:**
```json
{
  "id": "rev-567-890",
  "orderId": "order-123-456",
  "clientId": "abc123-def456-ghi789",
  "decoratorId": "xyz789-abc123-def456",
  "rating": 5,
  "comment": "Trabalho impecável! A festa ficou linda, superou expectativas!",
  "createdAt": "2026-05-22T18:00:00Z"
}
```

---

## 📊 ÍNDICES E RELACIONAMENTOS

Para facilitar consultas, são mantidos índices adicionais:

### **Pedidos por Cliente** (`client_orders:{clientId}`)
Array com IDs dos pedidos do cliente
```json
["order-123-456", "order-789-012"]
```

### **Propostas por Pedido** (`order_proposals:{orderId}`)
Array com IDs das propostas de um pedido
```json
["prop-789-012", "prop-345-678"]
```

### **Propostas por Decorador** (`decorator_proposals:{decoratorId}`)
Array com IDs das propostas enviadas pelo decorador
```json
["prop-789-012", "prop-111-222"]
```

### **Mensagens por Pedido** (`order_messages:{orderId}`)
Array com IDs das mensagens de um pedido
```json
["msg-345-678", "msg-901-234"]
```

### **Avaliações por Decorador** (`decorator_reviews:{decoratorId}`)
Array com IDs das avaliações recebidas
```json
["rev-567-890", "rev-123-456"]
```

---

## 🔐 AUTENTICAÇÃO

A autenticação de usuários é gerenciada pelo **Supabase Auth**, que mantém:
- Credenciais de login (email/senha)
- Sessões de usuário
- Tokens de acesso
- Metadados do usuário (nome, telefone, role)

---

## 📁 STORAGE

O **Supabase Storage** é usado para armazenar:
- Fotos de referência dos pedidos dos clientes
- Fotos do portfólio dos decoradores

**Bucket:** `make-d896787c-photos`
- Privado (requer autenticação)
- URLs assinadas com validade de 1 ano
- Limite de 10MB por arquivo

---

## 🔄 FLUXO DE DADOS

1. **Cliente cria pedido** → Salva em `order:{id}` e adiciona ao `client_orders:{clientId}`
2. **Decorador envia proposta** → Salva em `proposal:{id}` e adiciona aos índices
3. **Cliente aceita proposta** → Atualiza `order` com `decoratorId` e `proposal` com status
4. **Chat entre partes** → Mensagens salvas em `message:{id}` e indexadas em `order_messages`
5. **Cliente paga** → Cria `payment:{id}` e atualiza status do `order`
6. **Cliente avalia** → Cria `review:{id}`, atualiza rating do decorador

---

## 📝 OBSERVAÇÕES

- Todos os IDs são gerados usando `crypto.randomUUID()`
- Timestamps em formato ISO 8601
- Valores monetários em número (sem formatação)
- Arrays vazios são permitidos
- Campos opcionais podem ser `null` ou `undefined`

---

**Data de criação:** 16 de Março de 2026
**Versão:** 1.0
