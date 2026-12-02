# Painel de Recados Operacionais (Firebase + Web + Celular)

Aplicativo web interativo de comunicação direta entre técnicos e supervisão com login individual, sincronização em tempo real via **Firebase Firestore** e acesso tanto pelo computador (Web) quanto pelo celular.

## Funcionalidades
- **Sincronização em Tempo Real via Firebase:** Recados e usuários ficam salvos na nuvem do Firebase Firestore, permitindo que técnicos enviem recados do celular e o supervisor acompanhe instantaneamente de qualquer navegador ou aparelho.
- **Acesso Web e Celular:** Layout responsivo otimizado para smartphones e desktops, com suporte a atalho na tela inicial do celular.
- **Tela de Login Individual:** Técnicos e supervisores acessam com usuário e senha próprios.
- **Gestão de Usuários (Exclusivo Supervisores):** Aba dedicada para criar contas de **Técnico** (com setor) ou **Supervisor**, redefinir senhas, bloquear/desbloquear acessos ou excluir usuários.
- **Modo Técnico:** Envio de recados já identificados automaticamente com nome e setor do técnico logado, além de histórico privado dos próprios envios.
- **Modo Supervisor:** Leitura confidencial de todos os recados, indicadores (KPIs), filtros, busca, anotações internas e controle de status.

## Acessos Iniciais
- **Supervisor Admin:** usuário `admin` | senha `1234`
- **Técnico Exemplo:** usuário `tecnico` | senha `1234`

## Como Configurar e Manter Online pelo Firebase

### 1. Criar o projeto e o banco no Firebase
1. Acesse [console.firebase.google.com](https://console.firebase.google.com) e clique em **Criar um projeto**.
2. Dê um nome ao projeto (ex: `painel-recados-op`) e conclua a criação.
3. No menu lateral esquerdo, vá em **Criação > Firestore Database** e clique em **Criar banco de dados**.
4. Escolha a localização mais próxima (ex: `southamerica-east1`) e inicie no **modo de teste** (ou configure regras para leitura/escrita das coleções).
5. Ainda em **Criação > Authentication**, abra a aba **Sign-in method**, clique em **Anônimo** e ative a opção **Ativar** (usado para autenticar a conexão segura do app com o Firestore).

### 2. Pegar as credenciais do Firebase e colocar no `index.html`
1. Na página inicial do seu projeto no Firebase, clique no ícone de **engrenagem > Configurações do projeto**.
2. Em **Seus aplicativos**, clique no ícone **Web (`</>`)**, registre o app e copie o objeto `firebaseConfig`.
3. Abra o arquivo `index.html` e cole suas chaves dentro da constante `FIREBASE_CONFIG`:
   ```js
   const FIREBASE_CONFIG = {
     apiKey: "SUA_API_KEY",
     authDomain: "SEU_PROJETO.firebaseapp.com",
     projectId: "SEU_PROJETO",
     storageBucket: "SEU_PROJETO.appspot.com",
     messagingSenderId: "SEU_SENDER_ID",
     appId: "SEU_APP_ID"
   };
   ```

### 3. Manter online com link permanente (Firebase Hosting)
1. Instale o Node.js no computador (se ainda não tiver) e abra o terminal na pasta onde estão `index.html` e `README.md`.
2. Instale a ferramenta do Firebase CLI:
   ```bash
   npm install -g firebase-tools
   ```
3. Faça login na sua conta Google:
   ```bash
   firebase login
   ```
4. Inicie o hosting na pasta do projeto:
   ```bash
   firebase init hosting
   ```
   - Selecione seu projeto Firebase criado no passo 1.
   - Quando perguntar qual pasta usar como pública (`public directory`), digite `.` (ponto) para usar a raiz onde está o `index.html`.
   - Responda **No** para reescrever como single-page app (`Configure as a single-page app`), a menos que deseje.
5. Publique o site online:
   ```bash
   firebase deploy
   ```
6. O Firebase exibirá o link oficial (ex: `https://seu-projeto.web.app`). Sempre que alterar o `index.html`, basta rodar `firebase deploy` novamente para atualizar.

### 4. Acessar pelo celular
1. Abra o link `.web.app` no **Chrome** (Android) ou **Safari** (iPhone).
2. Faça login com usuário e senha.
3. Use o menu do navegador para **Adicionar à tela inicial** e ter acesso rápido como aplicativo.