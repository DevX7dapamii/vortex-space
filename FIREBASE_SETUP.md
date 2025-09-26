# 🔥 Hub Security - Configuração do Firebase

## ✅ Status Atual

O sistema Hub Security já está configurado e conectado ao Firebase com as seguintes credenciais:

- **Project ID**: `hubsecurity-4426b`
- **Database URL**: `https://hubsecurity-4426b-default-rtdb.firebaseio.com`
- **Auth Domain**: `hubsecurity-4426b.firebaseapp.com`

## 📊 Estrutura de Dados

### 1. Autenticação (Firebase Auth)
- Usuários autenticados via email/senha
- Verificação de email obrigatória
- Administradores definidos por lista de emails

### 2. Armários (lockers)
```json
{
  "lockers": {
    "userUID": {
      "lockerNumber": "123",
      "password": "senha_criptografada",
      "floor": "1º Andar",
      "openMethod": "manual", // ou "card"
      "userId": "userUID",
      "userEmail": "usuario@email.com",
      "userName": "usuario",
      "createdAt": 1642598400000,
      "updatedAt": 1642598400000
    }
  }
}
```

### 3. Dicas de Estudo (studyTips)
```json
{
  "studyTips": {
    "tip_001": {
      "title": "Técnica Pomodoro",
      "description": "Descrição detalhada da dica...",
      "author": "Nome do Autor",
      "category": "Técnicas de Estudo",
      "imageUrl": "https://exemplo.com/imagem.jpg",
      "createdAt": 1642598400000
    }
  }
}
```

### 4. Solicitações de Suporte (supportRequests)
```json
{
  "supportRequests": {
    "requestID": {
      "userId": "userUID",
      "userEmail": "usuario@email.com",
      "lockerNumber": "123",
      "floor": "1º Andar",
      "timestamp": 1642598400000,
      "status": "pending" // ou "resolved"
    }
  }
}
```

## 🚀 Inicialização de Dados

### Opção 1: Script Automático (Recomendado)

1. **Abra o Firebase Console**: https://console.firebase.google.com
2. **Selecione o projeto**: `hubsecurity-4426b`
3. **Vá para Realtime Database**
4. **Abra o console do navegador** (F12)
5. **Cole e execute**:
```javascript
// Copie o conteúdo do arquivo scripts/init-firebase-data.js
// E depois execute:
initializeHubSecurityData();
```

### Opção 2: Via Painel Administrativo

1. **Faça login** com um email de administrador:
   - `admin@senac.br`
   - `logistica@senac.br`
   - `hub@senac.br`
   - `admin@hubsecurity.com`

2. **Acesse o Painel Admin** via menu hambúrguer
3. **Adicione dicas manualmente** usando o formulário

### Opção 3: Manual via Firebase Console

1. Acesse **Realtime Database** no Firebase Console
2. Clique em **"+" para adicionar dados**
3. Use a estrutura JSON fornecida acima

## 🔐 Configuração de Administradores

Para adicionar novos administradores:

1. **Edite o arquivo**: `client/contexts/AdminContext.tsx`
2. **Adicione o email** na array `adminEmails`:
```typescript
const adminEmails = [
  'admin@senac.br',
  'logistica@senac.br',
  'hub@senac.br',
  'admin@hubsecurity.com',
  'novo-admin@email.com' // Adicione aqui
];
```
3. **Faça o deploy** da aplicação

## 📱 Teste das Funcionalidades

### 1. Teste de Usuário Regular
1. Crie uma conta com email não-admin
2. Configure um armário
3. Visualize dicas de estudo
4. Teste solicitação de suporte

### 2. Teste de Administrador
1. Login com email admin
2. Acesse painel administrativo
3. Adicione/edite dicas de estudo
4. Gerencie armários
5. Monitore suporte

## 🔧 Comandos de Manutenção

### Verificar Dados
```javascript
// No console do Firebase
firebase.database().ref().once('value', (snapshot) => {
  console.log(snapshot.val());
});
```

### Limpar Dados (CUIDADO!)
```javascript
// Limpar apenas dicas
firebase.database().ref('studyTips').remove();

// Limpar apenas suporte
firebase.database().ref('supportRequests').remove();
```

### Backup de Dados
```javascript
// Exportar todos os dados
firebase.database().ref().once('value', (snapshot) => {
  console.log('BACKUP:', JSON.stringify(snapshot.val(), null, 2));
});
```

## 🛡️ Regras de Segurança

### Regras Atuais do Realtime Database
```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null",
    "lockers": {
      "$uid": {
        ".read": "$uid === auth.uid",
        ".write": "$uid === auth.uid"
      }
    }
  }
}
```

### Regras Recomendadas para Produção
```json
{
  "rules": {
    "studyTips": {
      ".read": "auth != null",
      ".write": "auth != null && (auth.token.email.endsWith('@senac.br') || auth.token.email === 'admin@hubsecurity.com')"
    },
    "lockers": {
      "$uid": {
        ".read": "$uid === auth.uid || auth.token.email.endsWith('@senac.br')",
        ".write": "$uid === auth.uid"
      }
    },
    "supportRequests": {
      ".read": "auth != null",
      ".write": "auth != null"
    }
  }
}
```

## 🚨 Troubleshooting

### Problema: Dicas não aparecem
- Verifique se há dados em `studyTips` no Firebase
- Execute o script de inicialização
- Verifique a conexão com Firebase

### Problema: Admin não tem acesso
- Confirme se o email está na lista de admins
- Faça logout e login novamente
- Verifique o código em `AdminContext.tsx`

### Problema: Armários não salvam
- Verifique permissões do Firebase
- Confirme se o usuário está autenticado
- Verifique logs do console

## 📞 Suporte

Para dúvidas técnicas:
1. Verifique os logs do console do navegador
2. Consulte a documentação do Firebase
3. Verifique os arquivos de configuração

## 🎯 Próximos Passos

1. **Produção**: Configurar regras de segurança mais restritivas
2. **Performance**: Implementar paginação para grandes volumes
3. **Backup**: Configurar backup automático
4. **Monitoramento**: Adicionar Analytics do Firebase
