# React

Repositório de estudos de React. Reúne dois projetos independentes que acompanham um curso: um criado com Create React App e outro com Vite. Cada um deve ser instalado e executado na sua própria pasta.

## Projetos

### [`vite/App1`](vite/App1) — React 19 + Vite

Projeto principal do curso, com componentes em `src/components/` (`Header`, `Corpo`, `Dados`, `Led`, `Caixa`, `GitHub`, `Nota`, `Numero`, `Relogio`, `Resultado`).

O `src/App.jsx` guarda, em comentários, o exemplo de cada aula, em ordem inversa (aula 1 a 7 no fim do arquivo). Os assuntos cobertos são:

- Componentes, props e JSX (aulas 1 a 7)
- Estilos e relógio (aulas 8 e 9)
- `useState` (aula 10)
- Eventos (aula 11)
- Renderização condicional (aula 12)
- Listas com `map` (aula 13)
- Formulários controlados (aulas 14 e 15)
- Elevação de estado (aula 16)
- Contenção com `children` (aula 17)
- `useEffect` (aula 19), o único exemplo ativo no momento

Requer Node.js (`.nvmrc`: v22.12.0).

```bash
cd vite/App1
npm install
npm run dev
```

Scripts: `dev`, `build`, `lint` e `preview`.

### [`cra/app01`](cra/app01) — Create React App

Projeto gerado com Create React App (`react-scripts` 5.0.1) e React 19, com os componentes `Header`, `Corpo`, `Dados` e `Relogio` e a configuração de testes padrão (Testing Library). Mantém o README gerado pelo CRA.

```bash
cd cra/app01
npm install
npm start
```

Scripts: `start`, `build`, `test` e `eject`.

## Estrutura

```text
.
├── cra/app01/    # Create React App
└── vite/App1/    # Vite
```
