# 🔤 Adivinha — Jogo de Adivinhar Palavras

Um jogo web interativo onde o jogador deve descobrir uma palavra de tecnologia letra por letra, com dicas e limite de tentativas.

---

## 📋 Sobre o Projeto

O **Adivinha** é um jogo desenvolvido em React que sorteia aleatoriamente uma palavra do universo da programação e desafia o jogador a descobri-la através de palpites letra a letra. A cada rodada o jogador recebe uma dica, vê as letras já utilizadas (certas e erradas) e tem um número limitado de tentativas baseado no tamanho da palavra.

---

## 🎮 Como Jogar

1. Uma palavra é sorteada aleatoriamente e uma **dica** é exibida na tela
2. O jogador digita **uma letra** por vez e clica em **Confirmar**
3. As letras corretas aparecem reveladas na palavra
4. As letras já usadas ficam registradas em **verde** (acerto) ou **vermelho** (erro)
5. O jogo termina quando:
   - ✅ O jogador descobre todas as letras — **vitória!**
   - ❌ O jogador esgota todas as tentativas — **derrota!**
6. Uma nova rodada começa automaticamente após cada resultado
7. É possível reiniciar a qualquer momento clicando no ícone de **restart** no header

> **Tentativas disponíveis:** tamanho da palavra + 5 tentativas extras

---

## 🗂️ Palavras do Jogo

O banco de palavras é temático — todas relacionadas ao universo de desenvolvimento:

| Palavra | Dica |
|---|---|
| CSS | Linguagem de estilos |
| REACT | Biblioteca para criar interfaces Web |
| HTML | Linguagem de marcação |
| JAVASCRIPT | Uma das linguagens de programação mais utilizadas no mundo |
| TYPESCRIPT | Para adicionar tipagem no Javascript |

> As palavras ficam em `src/utils/words.ts` — fácil de expandir adicionando novos objetos ao array `WORDS`.

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Versão | Uso |
|---|---|---|
| React | ^19.2 | Biblioteca de UI |
| TypeScript | ~6.0 | Tipagem estática |
| Vite | ^8.0 | Bundler e dev server |
| CSS Modules | — | Estilização com escopo por componente |
| Google Fonts | — | Fonte Noto Sans |

---

## 📁 Estrutura do Projeto

```
Game_adivinha/
├── public/
│   └── icon.svg                  # Favicon
├── src/
│   ├── App.tsx                   # Componente raiz — lógica central do jogo
│   ├── app.module.css            # Estilos do App
│   ├── global.css                # Estilos globais
│   ├── main.tsx                  # Entry point
│   ├── assets/
│   │   ├── logo.png              # Logo do jogo
│   │   ├── restart.svg           # Ícone de reiniciar
│   │   └── tip.svg               # Ícone de dica
│   ├── components/
│   │   ├── Header/               # Contador de tentativas + botão restart
│   │   ├── Tip/                  # Exibe a dica da palavra atual
│   │   ├── Letter/               # Célula de uma letra (correta, errada ou vazia)
│   │   ├── LettersUsed/          # Lista de letras já utilizadas
│   │   ├── Input/                # Campo para digitar a letra
│   │   └── Button/               # Botão de confirmar palpite
│   └── utils/
│       └── words.ts              # Banco de palavras e tipo Challenge
├── index.html
├── package.json
└── vite.config.ts
```

---

## ⚙️ Lógica do Jogo

Todo o estado e as regras estão centralizados no `App.tsx`:

- **`challenge`** — palavra e dica sorteadas da rodada atual
- **`score`** — quantidade de letras corretas descobertas até agora
- **`lettersUsed`** — array com cada letra tentada e se foi correta ou não
- **`letter`** — valor do input controlado

O limite de tentativas é calculado dinamicamente: `palavra.length + 5`. Assim, palavras maiores dão mais margem ao jogador.

---

## 🧩 Componentes

| Componente | Responsabilidade |
|---|---|
| `Header` | Exibe o logo, o contador `atual / máximo` de tentativas e o botão de restart |
| `Tip` | Mostra o ícone e o texto da dica da palavra sorteada |
| `Letter` | Renderiza uma célula de letra — vazia, correta (verde) ou errada (vermelho) — em tamanho normal ou pequeno |
| `LettersUsed` | Agrupa todas as letras já tentadas usando o componente `Letter` no tamanho pequeno |
| `Input` | Campo de texto limitado a 1 caractere para o palpite |
| `Button` | Botão genérico que recebe `title` e demais props nativas do `<button>` |

---

## 🚀 Como Rodar

**1. Clone o repositório:**
```bash
git clone <url-do-repositorio>
cd Game_adivinha
```

**2. Instale as dependências:**
```bash
npm install
```

**3. Inicie o servidor de desenvolvimento:**
```bash
npm run dev
```

Acesse `http://localhost:5173` no navegador.

---

## 📁 Scripts Disponíveis

| Script | Comando | Descrição |
|---|---|---|
| `dev` | `vite` | Dev server com HMR |
| `build` | `tsc -b && vite build` | Build de produção |
| `preview` | `vite preview` | Preview do build |

---

## 💡 Como Expandir o Banco de Palavras

Abra `src/utils/words.ts` e adicione novos objetos ao array `WORDS`:

```ts
{ id: 6, word: "NODEJS", tip: "Runtime JavaScript no servidor" },
{ id: 7, word: "DOCKER", tip: "Plataforma de containers" },
```

Cada objeto segue o tipo `Challenge: { id, word, tip }`.
