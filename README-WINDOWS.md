# 🎮 Albion Guild Voice - VERSÃO WINDOWS

App de voz para guildas de Albion Online. Funciona 100% no Windows (VPS ou local).

## ✅ O que mudou nesta versão

- ❌ Removido SQLite (precisava compilar C++)
- ✅ Usa JSON para guardar dados (simples, funciona direto)
- ✅ Sem dependências compiladas
- ✅ Funciona em Windows Server sem Visual Studio

## 🚀 Instalação na VPS Windows

### PASSO 1: Preparar VPS

1. Conecte na VPS via Área de Trabalho Remota (mstsc)
2. Instale Node.js LTS: https://nodejs.org
3. Verifique no CMD:
   ```cmd
   node --version
   npm --version
   ```

### PASSO 2: Enviar arquivos

Via RDP (mais fácil):
1. No seu PC, copie o ZIP
2. Cole na Área de Trabalho da VPS (Ctrl+C → Ctrl+V)
3. Extraia para C:\albion-server\

### PASSO 3: Instalar na VPS

Abra CMD como Administrador na VPS:

```cmd
cd C:\albion-server\albion-guild-voice
npm install
```

Isso vai funcionar sem erros agora! (sem better-sqlite3)

### PASSO 4: Inicializar banco de dados

```cmd
npm run init-db
```

Vai criar:
- data/users.json (com admin)
- data/invites.json

### PASSO 5: Abrir portas no Firewall

PowerShell como Admin:
```powershell
New-NetFirewallRule -DisplayName "Albion Voice" -Direction Inbound -Protocol TCP -LocalPort 3000 -Action Allow
```

Ou interface gráfica:
1. Painel de Controle → Firewall
2. Regras de Entrada → Nova Regra
3. Porta → TCP → 3000 → Permitir

### PASSO 6: Rodar servidor

```cmd
npm start
```

Deixe o CMD aberto! (Minimize se quiser)

Para rodar como serviço:
```cmd
npm install -g pm2
pm2 start server.js --name albion-voice
pm2 save
pm2 startup
```

## 🔧 Configurar App no seu PC

1. Extraia o ZIP no seu PC
2. Edite src/renderer/config.js:

```javascript
SERVER_URL: 'http://SEU-IP-DA-VPS:3000',
PEER_HOST: 'SEU-IP-DA-VPS',
```

3. No seu PC:
```cmd
cd C:\Users\SeuUsuario\Downloads\albion-guild-voice
npm install
npm run init-db
npm start
```

## 📁 Estrutura de dados

data/
├── users.json      # Contas dos membros
└── invites.json    # Códigos de convite

Backup: É só copiar esses arquivos!

## 🆘 Solução de problemas

"Cannot find module"
npm install

"Port 3000 in use"
netstat -ano | findstr :3000
taskkill /PID <numero> /F

Dados sumiram?
Verifique se pasta data/ existe e tem arquivos JSON.

Pronto para usar no Windows! 🎮
