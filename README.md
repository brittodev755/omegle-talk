# Omegle Talk - Chat Anônimo

## 💬 Descrição
Aplicação de chat anônimo inspirada no Omegle, desenvolvida em Vue.js com TypeScript, permitindo conversas em tempo real entre usuários aleatórios.

## 🚀 Tecnologias Utilizadas
- **Frontend**: Vue.js 3.5, TypeScript
- **Build**: Vite 6.0
- **WebSocket**: Comunicação em tempo real
- **Containerização**: Docker

## 📦 Instalação

### Pré-requisitos
- Node.js 16+
- NPM ou Yarn
- Docker (opcional)

### Instalação Local
```bash
# Clone o repositório
git clone <repository-url>
cd omegle-talk

# Instale dependências
npm install

# Inicie em modo desenvolvimento
npm run dev

# Build para produção
npm run build

# Preview da build
npm run preview
```

### Instalação com Docker
```bash
# Build da imagem
docker build -t omegle-talk .

# Execute o container
docker run -p 3000:3000 omegle-talk
```

## 🎯 Funcionalidades
- **Chat Anônimo**: Conversas sem necessidade de cadastro
- **Matching Aleatório**: Conexão automática com usuários online
- **Tempo Real**: Mensagens instantâneas via WebSocket
- **Interface Moderna**: Design limpo e intuitivo
- **Responsivo**: Funciona em desktop e mobile
- **TypeScript**: Código tipado e mais seguro

## 🔧 Configuração
1. **WebSocket**: Configure a URL do servidor WebSocket
2. **Ambiente**: Ajuste variáveis de ambiente se necessário
3. **Build**: Configure Vite para produção

## 🌐 Como Usar
1. Acesse a aplicação
2. Clique em "Entrar no Chat"
3. Aguarde conexão com outro usuário
4. Comece a conversar!
5. Use "Próximo" para trocar de parceiro

## 🛠️ Desenvolvimento
- **Hot Reload**: Desenvolvimento com recarga automática
- **TypeScript**: Tipagem estática para melhor DX
- **Vue 3**: Composition API e reatividade
- **Vite**: Build rápido e otimizado

## 🔒 Privacidade
- **Anônimo**: Nenhuma informação pessoal é coletada
- **Temporário**: Conversas não são armazenadas
- **Seguro**: Comunicação criptografada

## 🤝 Contribuição
Contribuições são bem-vindas! Abra uma issue ou envie um pull request.

## 📄 Licença
MIT License