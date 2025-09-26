# 📧 Configuração do Template EmailJS para Hub Security

## ✅ Credenciais Configuradas

As seguintes credenciais foram configuradas no sistema:

- **Service ID:** `service_aehx83d`
- **Template ID:** `template_z59be3i` 
- **Public Key:** `LlEJoAZECgMNex7e8PWiv`

## 📝 Template EmailJS Necessário

Para que o sistema funcione corretamente, você precisa configurar o template no EmailJS com as seguintes variáveis:

### **Variáveis do Template:**
- `{{to_email}}` - Email do destinatário
- `{{to_name}}` - Nome do usuário (extraído do email)
- `{{verification_code}}` - Código de 6 dígitos
- `{{expiry_minutes}}` - Tempo de expiração (10 minutos)
- `{{app_name}}` - Nome do aplicativo (Hub Security)

### **Template de Email Recomendado:**

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>Código de Verificação - Hub Security</title>
    <style>
        body { font-family: Arial, sans-serif; line-height: 1.6; color: #333; }
        .container { max-width: 600px; margin: 0 auto; padding: 20px; }
        .header { background: #2ECC71; color: white; padding: 20px; text-align: center; border-radius: 8px 8px 0 0; }
        .content { background: #f9f9f9; padding: 30px; border-radius: 0 0 8px 8px; }
        .code-box { background: #fff; border: 2px solid #2ECC71; padding: 20px; text-align: center; margin: 20px 0; border-radius: 8px; }
        .code { font-size: 32px; font-weight: bold; letter-spacing: 8px; color: #2ECC71; }
        .warning { background: #fff3cd; border: 1px solid #ffeaa7; padding: 15px; border-radius: 5px; margin: 20px 0; }
        .footer { text-align: center; font-size: 12px; color: #666; margin-top: 30px; }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🛡️ Hub Security</h1>
            <p>Código de Verificação</p>
        </div>
        
        <div class="content">
            <p>Olá <strong>{{to_name}}</strong>,</p>
            
            <p>Você solicitou acesso ao sistema Hub Security. Para completar seu login, use o código de verificação abaixo:</p>
            
            <div class="code-box">
                <div class="code">{{verification_code}}</div>
            </div>
            
            <div class="warning">
                <strong>⚠️ Importante:</strong>
                <ul>
                    <li>Este código expira em <strong>{{expiry_minutes}} minutos</strong></li>
                    <li>Você tem até <strong>3 tentativas</strong> para inserir o código</li>
                    <li>Se você não solicitou este código, ignore este email</li>
                </ul>
            </div>
            
            <p>Para sua segurança:</p>
            <ul>
                <li>✅ Nunca compartilhe este código com ninguém</li>
                <li>✅ O Hub Security nunca solicitará este código por telefone</li>
                <li>✅ Use apenas no site oficial do Hub Security</li>
            </ul>
            
            <p>Se você tem dúvidas sobre este email, entre em contato com nossa equipe de segurança.</p>
            
            <p>Atenciosamente,<br>
            <strong>Equipe {{app_name}}</strong></p>
        </div>
        
        <div class="footer">
            <p>Este é um email automático do sistema de segurança do Hub Security.</p>
            <p>Por favor, não responda este email.</p>
        </div>
    </div>
</body>
</html>
```

### **Template Simples (Alternativo):**

Se preferir um template mais simples:

```
Assunto: Código de Verificação - Hub Security

Olá {{to_name}},

Seu código de verificação para o Hub Security é:

{{verification_code}}

Este código expira em {{expiry_minutes}} minutos.

Se você não solicitou este código, ignore este email.

Atenciosamente,
Equipe {{app_name}}
```

## ⚙️ Como Configurar no EmailJS

### **1. Acesse sua conta EmailJS:**
- Vá para: https://dashboard.emailjs.com/
- Faça login com sua conta

### **2. Navegue até Templates:**
- Clique em "Email Templates" no menu lateral
- Encontre o template com ID: `template_z59be3i`

### **3. Edite o Template:**
- Cole o código HTML ou texto acima
- Certifique-se de que todas as variáveis `{{}}` estão corretas
- Teste o template com dados de exemplo

### **4. Configure o Assunto:**
```
🔐 Código de Verificação - Hub Security
```

## 🧪 Teste do Sistema

### **Como Testar Agora:**

1. **Faça Login:** Use qualquer email/senha válido no sistema
2. **Aguarde Email:** O código será enviado automaticamente
3. **Verifique Email:** Procure na caixa de entrada (e spam)
4. **Insira Código:** Digite o código de 6 dígitos recebido
5. **Login Completo:** Acesso liberado após verificação!

### **Fallback de Segurança:**
Se o email falhar por qualquer motivo, o código ainda aparecerá no console do navegador como backup para desenvolvimento.

## 📊 Logs do Sistema

O sistema agora exibe logs detalhados:

```javascript
📧 Enviando código de verificação para user@email.com...
✅ Email enviado com sucesso para user@email.com
```

Ou em caso de erro:
```javascript
❌ Erro ao enviar email de verificação: [erro]
🔐 [FALLBACK] Código de verificação para user@email.com: 123456
```

## 🎯 Resultado

Com essas configurações, o Hub Security agora:

- ✅ **Envia emails reais** de verificação
- ✅ **Template profissional** personalizado
- ✅ **Fallback para desenvolvimento** em caso de erro
- ✅ **Logs detalhados** para monitoramento
- ✅ **Sistema robusto** e confiável

**O sistema de verificação por email real está ativo!** 🚀
