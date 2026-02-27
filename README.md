📘 Header Reutilizável com Storybook (React Native)
📌 Descrição da Atividade

Este projeto tem como objetivo a criação de um componente Header reutilizável em React Native, utilizando o Storybook on-device como ferramenta de documentação e visualização dos componentes.

O Storybook permite visualizar o componente de forma isolada, além de testar variações e alterar propriedades (props) dinamicamente.

🎯 Objetivos

Criar um componente Header reutilizável

Utilizar props para personalização do componente

Documentar o componente com Storybook on-device

Criar stories demonstrando variações do Header

Permitir edição das props diretamente no Storybook

🧩 Componente Header

O componente Header possui as seguintes propriedades:

Prop	Tipo	Descrição
title	string	Título exibido no Header
showButton	boolean	Define se o botão de ação será exibido
Exemplo de uso:
<Header title="Meu App" showButton={true} />
📚 Storybook

O Storybook foi configurado no modo on-device, permitindo que o componente seja visualizado diretamente no aplicativo (Expo Go ou emulador).

Stories criadas:

Default: Header apenas com título

ComBotao: Header com título e botão de ação

As props podem ser alteradas em tempo real através dos Controls do Storybook.

🗂 Estrutura do Projeto
header-storybook/
├─ .storybook/
│  ├─ index.ts
│  ├─ main.ts
│  └─ preview.ts
├─ app/
│  └─ (tabs)/
│     └─ index.tsx
├─ components/
│  └─ Header/
│     ├─ Header.tsx
│     └─ Header.stories.tsx
├─ package.json
└─ README.md
▶️ Como Executar o Projeto
1️⃣ Instalar dependências
npm install
2️⃣ Executar o projeto
npx expo start
3️⃣ Visualizar o Storybook

Abrir o app no Expo Go (celular)

Ou em um emulador Android / iOS

⚠️ Observação:
O Storybook utilizado é on-device, portanto não funciona no navegador (localhost).

🛠 Tecnologias Utilizadas

React Native

Expo

TypeScript

Storybook (on-device)

✅ Conclusão

Com este projeto, foi possível criar e documentar um componente reutilizável utilizando o Storybook, facilitando a visualização, testes e manutenção de componentes em aplicações React Native.
