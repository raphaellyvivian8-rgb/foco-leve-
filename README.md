# Foco Leve

**Matemática em etapas, com tempo e sem pressa.**

O Foco Leve é um app web que ajuda estudantes com dificuldades de atenção, organização ou matemática a resolver contas e questões difíceis, um passo de cada vez. A pessoa digita a conta, e o app explica como se fosse a primeira vez que ela vê aquilo, com exemplos e exercícios no final.

Projeto desenvolvido no **Hackathon do IX InovaIF · Semana Tecnológica** (tema "Do código ao critério"), no **IFPB Campus Avançado Soledade**, em novembro de 2026, dentro do desafio **"Compreender para incluir: IA com critério para uma aprendizagem acessível"**.

Frentes escolhidas pela equipe: **Matemática em etapas** e **Organização e foco**.

## Equipe

- Vivian Raphaelly
- Jessyca Aquino
- Taina Caja

## O que o Foco Leve faz

### Explicação passo a passo
- Você escreve uma conta ou um problema (por exemplo `(3 + 5) · 2 − 4 ÷ 2` ou "quanto é 15% de 80?") e aperta **Explicar**.
- A resposta vem em **passos pequenos**, um por tela, com linguagem de iniciante, frases curtas, barra de progresso e a resposta final em destaque.
- Em questões difíceis ou escritas em frase, a explicação começa por **"O que ele pede?"** e **"Qual é o plano?"** antes de calcular.
- Quando faz sentido, há um passo final de **conferência** do resultado.

### Contas simples sem IA
Somas, subtrações, multiplicações, divisões, porcentagem (`20% de 50`) e equações como `x + 5 = 12` são resolvidas pelo próprio app, por regras, em qualquer lugar. O resultado é sempre calculado e conferido pela conta inversa.

### Exercícios no final
- Cada explicação termina com **3 exercícios** parecidos com a conta original, com números diferentes.
- A resposta de cada exercício fica escondida em **"Ver a resposta"**, para a pessoa tentar antes.
- O nível pode ser **Fácil, Médio ou Difícil**, e há botões de **contas fáceis para testar**.

### Cronômetro por questão
- Cada questão e cada exercício tem seu **tempo para terminar**.
- O cronômetro permite pausar, somar mais 5 minutos e concluir, sem pressão.

### Outras ferramentas de matemática
Resolvedores passo a passo de equação do 2º grau, equação do 1º grau e regra de três.

### Conforto visual
Tema **automático, claro ou escuro**, botões grandes, boa leitura e uma ação por vez.

### Login e dados salvos
Com **Firebase**, a pessoa entra com Google ou com email e senha, e o app guarda, só para ela, o tema, o nível e as últimas contas resolvidas.

## Como a IA é usada (com critério)

A IA (Claude) foi usada de duas formas:

1. **Para construir o app.** O código foi feito pedindo ao Claude, em uma conversa com ajustes: a ideia inicial, correções de layout (lista desalinhada e campo de minutos fora do cartão, que a equipe encontrou no teste), o cronômetro por questão, o foco em matemática, o tema claro e escuro e o login.
2. **Para explicar contas mais complexas** dentro do app, pedindo respostas em passos curtos e em formato estruturado.

O que decidimos:
- **Não diagnosticar.** O app apoia o estudo e não detecta TDAH nem outra condição.
- **Sem dados reais.** Só usamos exemplos inventados de contas.
- **IA conferida.** Nada vai para a entrega sem ser lido, testado e corrigido. Contas simples são calculadas por regra e conferidas pela conta inversa, e as respostas da IA devem ser conferidas com calculadora ou com o professor.
- **Sem estereótipos.** Nenhuma explicação fala em falta de esforço ou de interesse.

## Tecnologias

- HTML, CSS e JavaScript em um único arquivo (`index.html`)
- Firebase Authentication e Cloud Firestore
- GitHub Pages para hospedagem
- Claude (Anthropic) para as explicações de contas mais complexas

## Como configurar

1. Crie um projeto no [console do Firebase](https://console.firebase.google.com) e registre um app **Web**.
2. Em **Authentication**, ative os provedores **Google** e **E-mail/senha**.
3. Em **Firestore Database**, crie o banco e use estas regras:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{db}/documents {
       match /users/{uid}/{document=**} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
     }
   }
   ```

4. No `index.html`, preencha `FL_CONFIG` com `apiKey`, `authDomain`, `projectId` e `appId` do seu app.
5. Hospede o arquivo (por exemplo, no GitHub Pages) e adicione o endereço do site em **Authentication > Configurações > Domínios autorizados**.

Para testar no computador, rode `python -m http.server 8000` na pasta do projeto e abra `http://localhost:8000`. O login com Google não funciona abrindo o arquivo direto.

### Sobre a IA fora do Claude
As explicações de contas complexas precisam de um servidor intermediário. O campo `aiUrl` em `FL_CONFIG` espera o endereço de uma função (por exemplo, uma Cloud Function) que receba o texto e devolva a resposta do Claude, com a chave da API guardada apenas no servidor. Sem isso, as contas simples continuam funcionando normalmente.

## Licença e agradecimentos

Projeto educacional feito por estudantes do IFPB Campus Soledade. Agradecimento à organização do IX InovaIF.
