# Hub Security - Sistema Administrativo

## Visão Geral

O sistema administrativo do Hub Security permite que administradores gerenciem dicas de estudo e monitorem solicitações de suporte dos usuários.

## Como Tornar-se Administrador

Para acessar o painel administrativo, seu email deve estar na lista de administradores. Por padrão, os seguintes emails têm acesso administrativo:

- `admin@senac.br`
- `logistica@senac.br`
- `hub@senac.br`
- `admin@hubsecurity.com`

### Adicionando Novos Administradores

Para adicionar novos emails de administradores:

1. Edite o arquivo `client/contexts/AdminContext.tsx`
2. Adicione o email na array `adminEmails`
3. Faça o deploy da aplicação

## Funcionalidades Administrativas

### 1. Painel Principal (/admin)

O painel administrativo exibe:
- **Estatísticas gerais**: Total de dicas, suporte pendente, etc.
- **Dicas de Estudo**: Listagem com opções de editar/excluir
- **Solicitações de Suporte**: Monitor de pedidos de ajuda dos usuários

### 2. Gerenciamento de Dicas de Estudo

#### Adicionar Nova Dica
- Acesse `/admin/add-tip` ou clique em "Nova Dica" no painel
- Preencha os campos obrigatórios:
  - **Título**: Até 100 caracteres
  - **Descrição**: Até 500 caracteres
  - **Autor**: Nome do criador da dica
- Campos opcionais:
  - **Categoria**: Selecione uma das categorias disponíveis
  - **URL da Imagem**: Link para imagem ilustrativa

#### Editar Dica Existente
- No painel administrativo, clique no botão "Editar" na dica desejada
- Modifique os campos necessários
- Clique em "Atualizar Dica"

#### Excluir Dica
- No painel administrativo, clique no botão "Excluir" na dica desejada
- Confirme a exclusão na janela de confirmação

### 3. Monitoramento de Suporte

#### Visualizar Solicitações
- Na aba "Suporte" do painel administrativo
- Veja todas as solicitações com informações do usuário
- Solicitações pendentes aparecem destacadas

#### Resolver Solicitação
- Clique em "Marcar como Resolvido" para atualizar o status
- A solicitação sairá da lista de pendentes

## Estrutura de Dados no Firebase

### Dicas de Estudo (studyTips)
```json
{
  "tipId": {
    "title": "Título da dica",
    "description": "Descrição detalhada",
    "author": "Nome do autor",
    "category": "Categoria da dica",
    "imageUrl": "URL da imagem (opcional)",
    "createdAt": 1642598400000
  }
}
```

### Solicitações de Suporte (supportRequests)
```json
{
  "requestId": {
    "userId": "UID do usuário",
    "userEmail": "email@exemplo.com",
    "lockerNumber": "123",
    "floor": "1º Andar",
    "timestamp": 1642598400000,
    "status": "pending" // ou "resolved"
  }
}
```

## Categorias Disponíveis

- Técnicas de Estudo
- Organização
- Memorização
- Produtividade
- Motivação
- Tecnologia
- Saúde Mental
- Preparação para Provas
- Gestão do Tempo
- Outros

## Dados de Exemplo

Para adicionar dados de exemplo no Firebase Realtime Database:

1. Abra o console do Firebase
2. Navegue até o Realtime Database
3. Execute o script em `scripts/add-sample-tips.js`

## Fluxo de Trabalho Recomendado

1. **Criação de Conteúdo**:
   - Crie dicas de estudo regulares para manter os usuários engajados
   - Use imagens relevantes para ilustrar as dicas
   - Varie as categorias para atender diferentes necessidades

2. **Monitoramento**:
   - Verifique regularmente o painel para solicitações de suporte pendentes
   - Responda rapidamente às solicitações (meta: 2 minutos)
   - Marque como resolvido após atender o usuário

3. **Manutenção**:
   - Revise e atualize dicas desatualizadas
   - Remova conteúdo que não seja mais relevante
   - Monitore feedback dos usuários

## Segurança

- Apenas usuários com emails autorizados podem acessar o painel admin
- Todas as ações são registradas no Firebase
- Recomenda-se usar emails institucionais para administradores

## Suporte Técnico

Para dúvidas técnicas sobre o sistema administrativo, consulte:
- Documentação do Firebase: https://firebase.google.com/docs
- Código fonte em: `client/pages/admin/`
- Contexto de admin em: `client/contexts/AdminContext.tsx`
