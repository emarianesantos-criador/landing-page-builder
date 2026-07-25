# 📡 API Reference

## Base URL

```
http://localhost:3001/api
```

## Authentication

Todas as requisições autenticadas devem incluir o header:

```
Authorization: Bearer <JWT_TOKEN>
```

---

## 🔐 Autenticação

### POST `/auth/register`

Criar nova conta

**Request:**
```json
{
  "email": "user@example.com",
  "name": "John Doe",
  "password": "secure_password",
  "phone": "+55 11 99999-9999"
}
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "name": "John Doe"
  }
}
```

### POST `/auth/login`

Login na conta

**Request:**
```json
{
  "email": "user@example.com",
  "password": "secure_password"
}
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "uuid",
    "email": "user@example.com"
  }
}
```

---

## 📄 Landing Pages

### GET `/pages`

Listar todas as landing pages do usuário

**Response:**
```json
{
  "pages": [
    {
      "id": "uuid",
      "title": "My First Page",
      "slug": "my-first-page",
      "domain": "www.example.com",
      "published": false,
      "created_at": "2024-01-15T10:30:00Z",
      "updated_at": "2024-01-15T10:30:00Z"
    }
  ]
}
```

### POST `/pages`

Criar nova landing page

**Request:**
```json
{
  "title": "My Landing Page",
  "slug": "my-landing-page",
  "template": "default"
}
```

**Response:**
```json
{
  "id": "uuid",
  "title": "My Landing Page",
  "slug": "my-landing-page",
  "published": false
}
```

### GET `/pages/:id`

Obter detalhes de uma landing page

**Response:**
```json
{
  "id": "uuid",
  "title": "My Landing Page",
  "slug": "my-landing-page",
  "domain": "www.example.com",
  "json_data": {
    "sections": [...]
  },
  "published": false
}
```

### PATCH `/pages/:id`

Atualizar landing page

**Request:**
```json
{
  "title": "Updated Title",
  "json_data": {
    "sections": [...]
  }
}
```

### DELETE `/pages/:id`

Deletar landing page

**Response:**
```json
{
  "success": true,
  "message": "Page deleted"
}
```

---

## 🔲 Seções

### GET `/pages/:pageId/sections`

Listar todas as seções

**Response:**
```json
{
  "sections": [
    {
      "id": "uuid",
      "type": "hero",
      "order": 1,
      "visible": true,
      "content": {
        "title": "Welcome",
        "image": "https://...",
        "gradient_fade": 0.3
      }
    }
  ]
}
```

### POST `/pages/:pageId/sections`

Criar nova seção

**Request:**
```json
{
  "type": "hero",
  "content": {
    "title": "Welcome",
    "image": "https://..."
  }
}
```

### PATCH `/pages/:pageId/sections/:sectionId`

Atualizar seção

**Request:**
```json
{
  "content": {
    "title": "Updated Title"
  },
  "order": 2,
  "visible": true
}
```

### DELETE `/pages/:pageId/sections/:sectionId`

Deletar seção

---

## 💳 Checkout & PIX

### POST `/checkout/initiate`

Iniciar transação PIX

**Request:**
```json
{
  "amount": 99.90,
  "items": [
    {
      "page_id": "uuid",
      "quantity": 1
    }
  ],
  "user_email": "user@example.com",
  "user_phone": "+55 11 99999-9999"
}
```

**Response:**
```json
{
  "transaction_id": "uuid",
  "pix_key": "user@example.com",
  "qr_code": "00020126360014br.gov.bcb...",
  "amount": 99.90,
  "expires_at": "2024-01-15T11:00:00Z"
}
```

### GET `/checkout/:transactionId/status`

Verificar status do pagamento

**Response:**
```json
{
  "transaction_id": "uuid",
  "status": "pending | confirmed | failed",
  "confirmed_at": "2024-01-15T10:35:00Z"
}
```

---

## 📸 Upload de Mídia

### POST `/media/upload`

Upload de imagem

**Request (multipart/form-data):**
```
file: <image_file>
type: hero | logo | service | testimonial
```

**Response:**
```json
{
  "id": "uuid",
  "url": "https://s3.amazonaws.com/...",
  "type": "hero",
  "size": 2048576
}
```

### DELETE `/media/:id`

Deletar mídia

---

## 🌐 Domínios

### GET `/domains/available`

Verificar disponibilidade de domínio

**Query:**
```
?domain=example.com.br
```

**Response:**
```json
{
  "domain": "example.com.br",
  "available": true,
  "price": 35.90
}
```

### POST `/domains/register`

Registrar domínio

**Request:**
```json
{
  "domain": "example.com.br",
  "registrant": {
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "+55 11 99999-9999",
    "cpf": "12345678901"
  }
}
```

**Response:**
```json
{
  "domain": "example.com.br",
  "status": "registered",
  "expires_at": "2025-01-15"
}
```

### GET `/domains/:domain/dns`

Obter instruções DNS

**Response:**
```json
{
  "domain": "example.com.br",
  "records": [
    {
      "type": "A",
      "name": "@",
      "value": "192.0.2.1"
    },
    {
      "type": "CNAME",
      "name": "www",
      "value": "example.com.br"
    }
  ]
}
```

---

## 🔗 Webhooks

### PIX Payment Confirmation

```
POST /webhooks/pix/payment-confirmed
```

**Payload:**
```json
{
  "transaction_id": "uuid",
  "amount": 99.90,
  "pix_key": "user@example.com",
  "timestamp": "2024-01-15T10:35:00Z"
}
```

---

## ❌ Error Responses

### 400 Bad Request
```json
{
  "error": "Invalid request",
  "message": "Field 'email' is required"
}
```

### 401 Unauthorized
```json
{
  "error": "Unauthorized",
  "message": "Invalid or expired token"
}
```

### 404 Not Found
```json
{
  "error": "Not found",
  "message": "Page not found"
}
```

### 500 Internal Server Error
```json
{
  "error": "Server error",
  "message": "Something went wrong"
}
```

---

## 📚 Exemplos de Uso

### cURL

```bash
# Login
curl -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password"}'

# Criar landing page
curl -X POST http://localhost:3001/api/pages \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"title":"My Page","slug":"my-page"}'
```

### JavaScript/Fetch

```javascript
const token = localStorage.getItem('token');

const response = await fetch('http://localhost:3001/api/pages', {
  method: 'GET',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  }
});

const data = await response.json();
console.log(data.pages);
```

---

## 📖 Rate Limiting

- 100 requisições por minuto por IP
- Headers de rate limit: `X-RateLimit-Limit`, `X-RateLimit-Remaining`

## 🔄 Versionamento

API version: `v1`

---

**Última atualização: 2024-01-15**
