# 🎫 Bot de Tickets Discord - Sistema Completo v2

Bot de tickets totalmente configurável via interface interativa usando Discord.js v14 com **Discord Components V2**.

## ⚠️ **AVISO IMPORTANTE - CRÉDITOS OBRIGATÓRIOS**

**Este bot possui proteção de créditos integrada. Se você remover os créditos "Criado por thedevs" ou alterar a descrição do bot, o bot NÃO FUNCIONARÁ.**

- ✅ Você pode alterar o **nome** do bot
- ❌ **NÃO** pode remover os créditos "Criado por thedevs" do painel
- ❌ **NÃO** pode alterar a descrição do bot (definida automaticamente)

## 📋 Funcionalidades Completas

### 🎨 **Sistema de Configuração Interativa**
- ✅ Painel de configuração totalmente interativo com Components V2
- ✅ Configuração via botões e modais (sem necessidade de comandos longos)
- ✅ Visualização em tempo real do status da configuração
- ✅ Suporte a banner/imagem personalizada no painel

### 🎫 **Sistema de Tickets**
- ✅ Criação de tickets por tipo de atendimento
- ✅ Painel de controle completo para staff
- ✅ Sistema de assumir ticket (apenas staff que assumiu pode usar o painel)
- ✅ Adicionar pessoas ao ticket
- ✅ Criar call (canal de voz) para o ticket
- ✅ Renomear ticket
- ✅ Transferir ticket entre categorias
- ✅ Adicionar notas internas
- ✅ Gerar transcrição completa do ticket
- ✅ Sistema de feedback com avaliação (1-5 estrelas)
- ✅ Notificações no PV para staff e membros
- ✅ Reabertura de tickets fechados

### 📊 **Sistema de Logs e Feedback**
- ✅ Canal de logs configurável
- ✅ Canal de feedbacks dedicado
- ✅ Transcrições automáticas ao fechar ticket
- ✅ Logs detalhados de todas as ações

### 🔒 **Recursos de Segurança**
- ✅ Prevenção de múltiplos tickets por usuário
- ✅ Controle de permissões automático
- ✅ Proteção contra remoção de créditos
- ✅ Validação de permissões em todas as ações

## 🚀 Instalação

### 1. Requisitos
- Node.js 16.9.0 ou superior
- Discord.js v14
- Bot do Discord com permissões adequadas

### 2. Instalação das Dependências

```bash
npm install
```

### 3. Configuração

Crie um arquivo `.env` na raiz do projeto:

```env
TOKEN=SEU_TOKEN_DO_BOT_AQUI
GUILD_ID=ID_DO_SERVIDOR_OPCIONAL
```

### 4. Iniciar o Bot

```bash
npm start
```

## 📖 Como Usar

### 1. Configurar o Painel de Tickets

Use o comando `/painel-ticket` para abrir o painel de configuração interativo:

1. **Categoria** (obrigatório): Selecione a categoria onde os tickets serão criados
2. **Título**: Configure o título do painel
3. **Descrição**: Configure a descrição do painel
4. **Instruções**: Configure as instruções para os usuários
5. **Horário**: Configure o horário de atendimento
6. **Cor**: Configure a cor do painel (hexadecimal)
7. **Cargo Suporte**: Selecione o cargo que terá acesso aos tickets
8. **Canal de Log**: Selecione o canal para logs
9. **Canal de Feedbacks**: Selecione o canal para feedbacks
10. **Banner/Imagem**: Adicione uma URL de imagem para o banner do painel
11. **Tipos de Atendimento**: Configure os tipos disponíveis (separados por vírgula)

Após configurar tudo, clique em **"Criar Painel"** para gerar o painel no canal atual.

### 2. Usar o Sistema de Tickets

#### Para Usuários:
1. Clique no menu de seleção no painel
2. Escolha o tipo de atendimento
3. Um canal privado será criado automaticamente
4. Descreva seu problema ou dúvida
5. Aguarde a resposta da equipe
6. Use o botão "Fechar Ticket" quando necessário

#### Para Staff:
1. **Assumir Ticket**: Clique em "Assumir Ticket" para assumir o atendimento
2. **Painel Staff** (disponível após assumir):
   - **Adicionar Pessoa**: Adicione outros usuários ao ticket
   - **Criar Call**: Crie um canal de voz para o ticket
   - **Renomear**: Renomeie o canal do ticket
   - **Transferir**: Transfira o ticket para outra categoria
   - **Adicionar Nota**: Adicione notas internas
   - **Gerar Transcrição**: Gere uma transcrição completa
   - **Notificar Staff**: Notifique outros staffs no PV
   - **Notificar Membro**: Notifique o membro no PV
3. **Fechar Ticket**: Feche o ticket (gera transcrição automaticamente)
4. **Avaliar Ticket**: Solicite feedback do usuário (1-5 estrelas)

### 3. Sistema de Feedback

Quando um ticket é fechado, o usuário pode avaliar o atendimento:
- Avaliação de 1 a 5 estrelas
- Mensagem de feedback opcional
- Feedback enviado ao canal configurado com informações completas

## ⚙️ Configurações Avançadas

### Persistência de Dados
O bot salva automaticamente:
- Configurações do painel (`data/ticket-configs.json`)
- Tickets ativos (`data/active-tickets.json`)

Os dados são salvos:
- Automaticamente a cada 30 segundos
- Ao fechar o bot (graceful shutdown)
- Ao criar/atualizar configurações

### Estrutura de Dados

**Configuração do Painel:**
```json
{
  "categoriaId": "ID_DA_CATEGORIA",
  "titulo": "Título do Painel",
  "descricao": "Descrição do Painel",
  "instrucoes": "Instruções para usuários",
  "horarioAtendimento": "Horário de atendimento",
  "cor": "#1a1a1a",
  "cargoSuporteId": "ID_DO_CARGO",
  "canalLogId": "ID_DO_CANAL",
  "canalFeedbackId": "ID_DO_CANAL",
  "bannerUrl": "URL_DA_IMAGEM",
  "tiposAtendimento": ["Tipo 1", "Tipo 2"]
}
```

## 🔧 Estrutura do Projeto

```
v2/
├── commands/
│   └── painel-ticket.js          # Comando de configuração
├── events/
│   ├── ready.js                  # Evento de inicialização
│   └── interactionCreate.js      # Handler de todas as interações
├── utils/
│   └── storage.js                # Sistema de persistência JSON
├── data/
│   ├── ticket-configs.json      # Configurações salvas
│   └── active-tickets.json       # Tickets ativos
├── index.js                      # Arquivo principal
├── package.json
├── .env                          # Variáveis de ambiente
└── README.md
```

## 📝 Permissões Necessárias

O bot precisa das seguintes permissões:
- ✅ Ver canais
- ✅ Enviar mensagens
- ✅ Gerenciar canais
- ✅ Gerenciar mensagens
- ✅ Usar comandos slash
- ✅ Embed Links
- ✅ Anexar arquivos (para transcrições)

## 🎨 Personalização

### Componentes V2 Utilizados
- `ContainerBuilder`: Container principal com cor de destaque
- `TextDisplayBuilder`: Texto estático com suporte a Markdown
- `SeparatorBuilder`: Separadores visuais
- `ButtonBuilder`: Botões interativos
- `StringSelectMenuBuilder`: Menu de seleção
- `UserSelectMenuBuilder`: Seleção de usuários
- `ChannelSelectMenuBuilder`: Seleção de canais
- `ModalBuilder`: Formulários modais
- `MediaGalleryBuilder`: Galeria de imagens (banner)

### Cores e Estilo
- Cor de destaque configurável (hexadecimal)
- Tema escuro por padrão
- Layout moderno com Components V2

## ⚠️ Notas Importantes

- ⚠️ **O bot possui proteção de créditos. Não remova os créditos "Criado por thedevs"**
- ⚠️ O bot verifica a descrição do bot automaticamente. Não altere a descrição do bot.
- ✅ Você pode alterar o nome do bot livremente
- ⚠️ A categoria deve existir antes de configurar o painel
- ⚠️ O cargo de suporte deve existir antes de configurar
- ⚠️ Os canais de log e feedback devem existir antes de configurar
- ⚠️ URLs de imagens devem ser válidas (jpg, png, gif, webp)

## 🐛 Solução de Problemas

### Bot não responde
- Verifique se o token está correto no `.env`
- Verifique as permissões do bot no servidor
- Verifique se os créditos não foram removidos

### Painel não aparece
- Verifique se a categoria foi configurada
- Verifique se o bot tem permissão para enviar mensagens no canal

### Tickets não são criados
- Verifique se o bot tem permissão para criar canais
- Verifique se a categoria existe
- Verifique se o usuário não tem um ticket aberto

## 📄 Licença

MIT

## 👨‍💻 Créditos

**Criado por thedevs**

Este bot foi desenvolvido com Discord.js v14 e Discord Components V2.

---

**⚠️ LEMBRE-SE: Remover os créditos fará com que o bot pare de funcionar!**
