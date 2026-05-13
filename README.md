App Saúde da Mulher

## Integrantes
- Cleison de Melo
- Arthur de Oliveira Mosconi
- Kelvin Eduardo de Lima

Sobre o Projeto
O App de Saúde Feminina foi desenvolvido com foco no acompanhamento do ciclo menstrual, bem‑estar e monitoramento de sintomas. 
O objetivo é fornecer uma experiência simples, intuitiva e moderna para ajudar usuárias a acompanharem informações importantes sobre saúde e rotina.

Tecnologias:
-React Native
-Expo SDK 54
-TypeScript
-Expo Router
-NativeWind / TailwindCSS
-PNPM
-Drizzle ORM

Estrutura do Projeto
saude-mulher-app/
│
├── app/                # Telas principais do aplicativo
├── assets/             # Imagens, ícones e arquivos estáticos
├── components/         # Componentes reutilizáveis
├── constants/          # Constantes do sistema
├── hooks/              # Hooks personalizados
├── lib/                # Bibliotecas auxiliares
├── server/             # Configurações e serviços
├── shared/             # Código compartilhado
├── tests/              # Testes
├── drizzle/            # Configuração do banco de dados
│
├── package.json
├── tsconfig.json
├── app.config.ts
├── tailwind.config.js

Processo de Desenvolvimento
O projeto foi desenvolvido utilizando o Visual Studio Code como ambiente principal de programação e o Expo Go para visualização e testes em tempo real no navegador configurado com uma tela 1080x2400, uma tela de celular.
Inicialmente foi realizada a instalação do Node.js separadamente no sistema operacional. Após isso, foram executados os seguintes comandos para configuração do ambiente e instalação das dependências do projeto:

npm install -g pnpm
pnpm install
npx expo install expo-dev-client
pnpm expo install expo-dev-cliente

Após a configuração do ambiente, o projeto foi iniciado utilizando:
pnpm expo start

Com isso está sendo desenvolvido o aplicativo através do Expo Go, permitindo acompanhar em tempo as alterações feitas no código durante o desenvolvimento da interface e funcionalidades.
