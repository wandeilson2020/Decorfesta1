# 🎉 FestaDecore - Aplicativo Mobile de Decoração de Festas

Aplicativo completo que conecta clientes a decoradores profissionais para festas e eventos.

## 📱 Sobre o Aplicativo

O FestaDecore é uma plataforma que facilita a contratação de decoradores de festas. Clientes podem criar pedidos detalhando suas necessidades, e decoradores podem enviar propostas competitivas.

## 🎯 Funcionalidades

### Para Clientes:
- ✅ Cadastro e login
- ✅ Criar pedido de decoração com detalhes
- ✅ Informar cidade, tipo de festa e data do evento
- ✅ Definir orçamento disponível
- ✅ Upload de fotos de referência
- ✅ Visualizar propostas de decoradores
- ✅ Aceitar propostas
- ✅ Chat em tempo real com decorador
- ✅ Pagamento pelo app
- ✅ Avaliar serviço prestado

### Para Decoradores:
- ✅ Cadastro profissional
- ✅ Perfil com portfólio de fotos
- ✅ Definir cidades atendidas
- ✅ Receber pedidos da sua região
- ✅ Enviar orçamentos personalizados
- ✅ Aceitar serviços
- ✅ Chat com clientes
- ✅ Receber e visualizar avaliações

## 🏗️ Arquitetura

### Frontend
- **React** com TypeScript
- **React Router** para navegação
- **Tailwind CSS** para estilização
- **Radix UI** para componentes
- **date-fns** para formatação de datas
- **Sonner** para notificações toast

### Backend
- **Supabase Edge Functions** (Hono server)
- **Supabase Auth** para autenticação
- **Supabase Storage** para fotos
- **KV Store** para banco de dados

## 📂 Estrutura de Pastas

```
/src/app/
├── components/
│   ├── auth/           # Telas de autenticação
│   │   ├── Login.tsx
│   │   ├── SignupClient.tsx
│   │   └── SignupDecorator.tsx
│   ├── client/         # Área do cliente
│   │   ├── ClientDashboard.tsx
│   │   ├── CreateOrder.tsx
│   │   ├── OrderDetails.tsx
│   │   ├── OrderProposals.tsx
│   │   ├── OrderChat.tsx
│   │   ├── Payment.tsx
│   │   └── Review.tsx
│   ├── decorator/      # Área do decorador
│   │   ├── DecoratorDashboard.tsx
│   │   ├── DecoratorProfile.tsx
│   │   ├── AvailableOrders.tsx
│   │   ├── DecoratorOrderDetails.tsx
│   │   └── CreateProposal.tsx
│   ├── ui/            # Componentes reutilizáveis
│   ├── Home.tsx
│   ├── Root.tsx
│   └── NotFound.tsx
├── contexts/
│   └── AuthContext.tsx
├── lib/
│   └── supabase.ts
├── routes.tsx
└── App.tsx

/supabase/functions/server/
├── index.tsx          # API backend completa
└── kv_store.tsx       # Utilitários KV Store
```

## 🗄️ Banco de Dados

O aplicativo usa o **Supabase KV Store** para persistência de dados. Consulte o arquivo `DATABASE_STRUCTURE.md` para detalhes completos sobre:

- Tabela de Usuários (clientes e decoradores)
- Tabela de Pedidos
- Tabela de Propostas
- Tabela de Mensagens (chat)
- Tabela de Pagamentos
- Tabela de Avaliações
- Índices e relacionamentos

## 🔐 Autenticação

O sistema usa **Supabase Auth** com:
- Email e senha
- Confirmação automática de email (ambiente de desenvolvimento)
- Roles separadas para cliente e decorador
- Sessões persistentes
- Tokens de acesso para API

## 🚀 Como Usar

### 1. Acesso Inicial
Abra o aplicativo e escolha entre:
- **Sou Cliente** - Para contratar decoradores
- **Sou Decorador** - Para oferecer serviços

### 2. Para Clientes

#### Criar Conta
1. Clique em "Criar Conta"
2. Preencha: nome, email, telefone e senha
3. Faça login

#### Criar Pedido
1. No dashboard, clique em "Novo Pedido"
2. Preencha:
   - Cidade do evento
   - Tipo de festa
   - Data do evento
   - Orçamento disponível
   - Descrição detalhada
   - Fotos de referência (opcional)
3. Clique em "Criar Pedido"

#### Receber e Aceitar Propostas
1. Entre no pedido
2. Vá para aba "Propostas"
3. Analise as propostas recebidas
4. Clique em "Aceitar Proposta" na melhor opção

#### Chat com Decorador
1. Após aceitar proposta
2. Acesse a aba "Chat"
3. Converse em tempo real

#### Pagar e Avaliar
1. Após o serviço ser concluído
2. Acesse "Pagamento"
3. Escolha forma de pagamento
4. Depois, acesse "Avaliar Serviço"
5. Dê nota de 1 a 5 estrelas
6. Escreva comentário

### 3. Para Decoradores

#### Criar Conta Profissional
1. Clique em "Criar Conta Profissional"
2. Preencha: nome, email, telefone
3. Adicione cidades atendidas
4. Escreva sobre você
5. Faça login

#### Completar Perfil
1. Acesse "Meu Perfil"
2. Adicione fotos do portfólio
3. Atualize bio e cidades

#### Buscar Pedidos
1. Clique em "Pedidos Disponíveis"
2. Veja pedidos das suas cidades
3. Clique em um pedido para detalhes

#### Enviar Proposta
1. No pedido, clique "Criar Proposta"
2. Informe:
   - Valor a cobrar
   - Prazo em dias
   - Descrição detalhada do que inclui
3. Envie a proposta

#### Aguardar Aceitação
- Você será notificado quando a proposta for aceita
- Poderá conversar com o cliente via chat

## 💳 Pagamentos

**Observação:** Este é um ambiente de demonstração. Nenhum pagamento real é processado.

Métodos disponíveis:
- Cartão de Crédito
- Cartão de Débito
- PIX
- Boleto Bancário

## ⭐ Sistema de Avaliações

- Clientes avaliam decoradores após o serviço
- Notas de 1 a 5 estrelas
- Comentários públicos
- Rating médio calculado automaticamente
- Visível no perfil do decorador

## 🎨 Design

- Interface mobile-first responsiva
- Cores principais:
  - Roxo (#7C3AED) para clientes
  - Rosa (#EC4899) para decoradores
- Componentes modernos e acessíveis
- Animações suaves
- Toast notifications

## 🔧 Tecnologias Utilizadas

- **React 18.3.1**
- **TypeScript**
- **Tailwind CSS v4**
- **React Router 7**
- **Supabase**
- **Radix UI**
- **Lucide Icons**
- **date-fns**
- **Motion** (Framer Motion)

## 📝 Observações Importantes

1. **Email Server:** Como não há servidor de email configurado, as contas são confirmadas automaticamente
2. **Pagamentos:** Os pagamentos são simulados - nenhuma transação real é processada
3. **Chat:** Atualiza a cada 5 segundos (polling), não é realtime websocket
4. **Storage:** Fotos limitadas a 10MB cada

## 🐛 Troubleshooting

### Não consigo fazer login
- Verifique se email e senha estão corretos
- Certifique-se de ter criado conta primeiro

### Não vejo pedidos disponíveis (decorador)
- Verifique se adicionou cidades no seu perfil
- Pedidos só aparecem se houver na sua cidade

### Chat não atualiza
- O chat atualiza a cada 5 segundos
- Aguarde alguns segundos para novas mensagens

### Erro ao enviar fotos
- Verifique o tamanho (máx 10MB)
- Use formatos: JPG, PNG, WEBP

## 📞 Suporte

Para dúvidas ou problemas, este é um projeto de demonstração desenvolvido no Figma Make.

---

**Desenvolvido com ❤️ usando Figma Make**
