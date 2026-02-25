# 🎮 Albion Guild Voice - Simplificado

App de voz estilo Discord para guildas de Albion Online.

## ✅ Como funciona

1. **Cria conta** → Entra direto (sem aprovação)
2. **Faz login** → Acessa canais de voz
3. **Só entra** se tiver conta criada

## 🚀 Instalação Rápida

### 1. Configurar Servidor VPS

```bash
# Envie para VPS e execute:
scp -r server-producao/ usuario@SEU-IP-VPS:/home/usuario/
ssh usuario@SEU-IP-VPS
cd server-producao
chmod +x deploy.sh
./deploy.sh
```

### 2. Configurar App

Edite `src/renderer/config.js`:
```javascript
SERVER_URL: 'http://SEU-IP-VPS:3000'
PEER_HOST: 'SEU-IP-VPS'
```

### 3. Rodar App

```bash
npm install
npm run init-db    # Cria admin: admin/admin123
npm start
```

## 🎮 Uso

### Primeiro acesso (Admin):
- Usuário: `admin`
- Senha: `admin123`
- **Mude a senha!**

### Membros da guilda:
1. Baixam o app
2. Clicam em "Criar Conta"
3. Preenchem dados
4. **Entram direto** nos canais de voz

## 🔧 Recursos

- ✅ **Cadastro automático** - Sem aprovação
- ✅ **Só membros cadastrados** acessam
- ✅ **Canais:** Geral, PvP, PvE, ZvZ
- ✅ **Compartilhamento de tela**
- ✅ **Cargos:** Admin, Oficial, Membro
- ✅ **Convites opcionais** (códigos de acesso)
- ✅ **Banimento** de usuários

## 🛡️ Segurança

- Senhas criptografadas
- Apenas usuários cadastrados entram
- Admin pode banir e gerenciar cargos
- Convites limitados (opcional)

## 📞 Comandos

```bash
# VPS
docker-compose logs -f
docker-compose restart

# App local
npm start          # Desenvolvimento
npm run build-win  # Criar instalador
```

---

**Simples e direto!** ⚔️
