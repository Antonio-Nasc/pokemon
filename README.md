# Pokémon App

Aplicativo mobile em React Native (CLI) que consome a [PokéAPI](https://pokeapi.co/), feito para praticar cache e paginação com TanStack Query.

## Funcionalidades

- Listagem de Pokémon com scroll infinito
- Tela de detalhes de cada Pokémon
- Busca por nome (a partir de 3 letras) ou por número, com debounce
- Cache das consultas com TanStack Query
- Tema via React Native Paper

## Tecnologias

React Native 0.83, TypeScript, TanStack Query, React Navigation, React Native Paper e Axios.

## Estrutura

```text
src/
├── actions/         # chamadas à PokéAPI
├── config/          # cliente HTTP, helpers e tema
├── domain/          # entidades
├── infrastructure/  # interfaces da API e mappers
└── presentation/    # telas, componentes, hooks e navegação
```

## Como executar

Pré-requisitos: Node.js 20+, pnpm e o [ambiente do React Native](https://reactnative.dev/docs/set-up-your-environment) configurado.

```bash
git clone https://github.com/Antonio-Nasc/pokemon.git
cd pokemon
pnpm install
pnpm start
```

Em outro terminal:

```bash
pnpm android
```

No iOS, rode `bundle install` e `bundle exec pod install` (dentro de `ios/`) antes de `pnpm ios`.
