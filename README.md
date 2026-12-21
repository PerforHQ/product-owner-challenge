# Desafio prático – Product Owner

Bem-vindo(a) à etapa prática do processo seletivo para **Product Owner** da **Perfor Indústria de Máquinas Ltda**.

Neste teste, você vai investigar uma demanda real de cliente e documentá-la como uma **história de usuário**. Leia este documento com atenção antes da sessão. Todas as informações sobre o formato, a demanda e a entrega estão aqui.

---

## Sumário

- [Como vai funcionar](#como-vai-funcionar)
- [Antes da sessão](#antes-da-sessão)
- [A demanda](#a-demanda)
- [Estrutura da história de usuário](#estrutura-da-história-de-usuário)
- [Entrega](#entrega)
- [Regras](#regras)
- [O que esperamos](#o-que-esperamos)
- [Dúvidas](#dúvidas)

---

## Como vai funcionar

O teste é feito **ao vivo, por videochamada**, com **câmera ligada e tela compartilhada** durante toda a sessão. A data, o horário e o link da chamada são enviados individualmente por e-mail.

A sessão dura cerca de **40 minutos** e tem três etapas:

| Etapa | Duração | O que acontece |
|---|---|---|
| 1. Entrevista com o cliente | 10 min | Um avaliador interpreta a cliente que fez a solicitação. Você pode fazer todas as perguntas que achar necessárias para entender a demanda. |
| 2. Escrita da história | 20 min | Com as informações levantadas, você escreve a história de usuário seguindo a [estrutura indicada](#estrutura-da-história-de-usuário). |
| 3. Apresentação | 10 min | Você apresenta a história e responde a perguntas sobre as suas escolhas. |

> **Importante:** as informações necessárias para escrever uma boa história **não estão todas neste documento**. Parte delas só aparece durante a entrevista com o cliente.

---

## Antes da sessão

Tenha à mão:

- Computador com câmera, microfone e conexão estável à internet.
- O aplicativo de videochamada indicado no e-mail de agendamento, já instalado e testado.
- Um editor de texto de sua preferência (VS Code, Bloco de Notas, Google Docs, Word etc.).
- Um arquivo vazio já criado com o nome indicado em [Entrega](#entrega), para economizar tempo.

Você pode (e deve) ler a demanda com antecedência e preparar as suas perguntas.

---

## A demanda

Mensagem enviada por **Mariana**, gerente financeira de uma distribuidora que utiliza o nosso sistema de gestão:

> "Oi, pessoal. Estou com um problema sério: o relatório de vendas do mês não bate com o que eu tenho no controle financeiro. Todo fechamento a gente perde horas conferindo na mão. Preciso que isso seja corrigido o quanto antes, porque a diretoria cobra esses números toda semana."

---

## Estrutura da história de usuário

A sua entrega deve seguir **exatamente** esta estrutura. Copie o modelo abaixo para o seu arquivo e preencha cada seção:

```markdown
# [Título da história]

## História
Como [tipo de usuário], quero [objetivo/ação], para [benefício/valor de negócio].

## Contexto
Breve descrição do problema e das informações relevantes levantadas na entrevista.

## Critérios de aceite
1. Dado [situação], quando [ação], então [resultado esperado].
2. Dado [situação], quando [ação], então [resultado esperado].

## Fora do escopo
- O que não será tratado nesta história.

## Observações
- Dúvidas em aberto, dependências ou riscos, se houver.
```

**Sobre cada seção:**

- **Título:** curto e descritivo; deve permitir identificar a história em um backlog.
- **História:** uma única frase no formato indicado.
- **Contexto:** objetivo e direto; não precisa transcrever a entrevista.
- **Critérios de aceite:** de preferência no formato *Dado / Quando / Então*. Devem ser testáveis e cobrir também os cenários de exceção que você identificar.
- **Fora do escopo:** deixe claro o que fica de fora e, se for o caso, o que pode virar outra história.
- **Observações:** opcional. Use se houver algo que ainda precise ser validado.

---

## Entrega

| Item | Especificação |
|---|---|
| **Formato** | Arquivo Markdown (`.md`) |
| **Nome do arquivo** | `historia-[seu-nome-sobrenome].md` (ex.: `historia-ana-souza.md`) |
| **Envio** | Por e-mail para **maciel.hogenn@perfor.com.br** |
| **Assunto do e-mail** | `Teste PO – [Seu nome completo]` |
| **Prazo** | Ao final da etapa 2 (escrita), **antes** do início da apresentação |
| **Tamanho** | Recomendamos que a história caiba em **uma página**. |

Envie **apenas um arquivo**. Na etapa de apresentação, compartilhe a tela com o arquivo enviado aberto.

Caso tenha algum problema técnico para enviar o e-mail, avise o avaliador na própria chamada. Nesse caso, você poderá colar o conteúdo no chat da videochamada.

---

## Regras

- O teste é **individual**.
- **Não é permitido** usar ferramentas de inteligência artificial (ChatGPT, Claude, Gemini, Copilot ou similares) durante a sessão.
- Câmera ligada e tela compartilhada durante todo o teste.
- Você pode consultar as anotações que preparou antes da sessão.
- Não abra *pull requests*, *issues* ou comentários neste repositório. A entrega é feita somente por e-mail.

---

## O que esperamos

Não existe uma única resposta certa. Queremos entender como você:

- **Investiga** uma demanda: as perguntas que faz e como chega à causa do problema.
- **Organiza** as informações em uma história clara e objetiva.
- **Define critérios de aceite** testáveis, incluindo exceções.
- **Toma decisões de escopo** e consegue justificá-las.

Uma história curta, clara e bem fundamentada vale mais do que um texto extenso.

---

## Dúvidas

Dúvidas sobre o formato ou necessidade de remarcar a sessão: envie um e-mail para **maciel.hogenn@perfor.com.br**.

Boa sorte!
