Welcome to the Rad-Saber-IA-Oficial wiki!
# RADSABER — Registro do Projeto

**Documento:** Estado atual, decisões e planejamento  
**Data do registro:** 28/11/2026  
**Projeto:** RadSaber — Menos pesquisa. Mais radiologia.  
**Repositório:** `welisonsa4/rad-saber-ia-oficial`  
**Branch:** `main`  
**Checkpoint:** `696f4ea`

---

## 1. Objetivo do projeto

O RadSaber é uma plataforma de consulta e apoio ao aprendizado em diagnóstico por imagem, direcionada a técnicos e tecnólogos em Radiologia, profissionais da área e estudantes.

Sua proposta é facilitar o acesso a informações práticas sobre exames, protocolos e orientações técnicas.

**Identidade do projeto:** Menos pesquisa. Mais radiologia.

## 2. Tecnologias utilizadas

- React 19
- TypeScript
- Vite
- CSS
- Git e GitHub
- StackBlitz como ambiente de desenvolvimento

## 3. Estado atual

O projeto possui uma página inicial, navegação institucional e uma área funcional dedicada à Tomografia Computadorizada.

### Funcionalidades e áreas existentes

- Página inicial e busca de exames.
- Página Sobre.
- Bibliografia.
- Área Aprenda.
- Área Dúvidas.
- Seleção de exames de Tomografia.
- Organização dos exames por região anatômica.
- Seleção de protocolos.
- Ficha técnica em tela dedicada.

### Fluxo de navegação da Tomografia

1. Seleção da região anatômica.
2. Seleção do exame.
3. Seleção do protocolo.
4. Abertura da ficha técnica em uma tela própria.
5. Possibilidade de retornar à etapa anterior.

A ficha técnica deve privilegiar leitura, organização, conteúdo centralizado e navegação intuitiva.

## 4. Estrutura atual dos arquivos

```text
src/
├── App.tsx
├── App.css
├── index.css
├── main.tsx
├── Pages/
│   ├── Tomografia.tsx
│   └── tomografia/
│       └── FichaTecnica.tsx
├── data/
│   └── exames/
│       ├── exames-tc.ts
│       └── protocolos-tc.ts
├── types/
│   └── exame.ts
├── utils/
│   └── busca-exames.ts
└── assets/
```

A estrutura representa a organização atual, não necessariamente a estrutura definitiva.

## 5. Identidade visual

A identidade visual aprovada segue uma linha clínica, tecnológica e profissional.

- Fontes: DM Sans e Manrope.
- Cores principais: navy `#101f35` e `#142b43`.
- Cores de destaque: ciano `#61ded0` e teal `#137e82`.
- Interface limpa, moderna e funcional.
- Boa legibilidade e contraste.
- Evitar excesso de elementos, informações e rolagem.

A área superior das interfaces internas precisa de atenção especial para melhorar a luminosidade e o contraste.

## 6. Decisões aprovadas sobre a Tomografia

- A TC é o foco funcional atual do desenvolvimento.
- Os exames devem ser organizados por regiões anatômicas.
- As variações de protocolos devem permanecer separadas.
- A ficha técnica deve abrir em uma tela própria.
- A navegação de retorno deve ser clara.
- Não apresentar orientações gerais antecipadamente na tela de seleção de protocolos.
- Não alterar conteúdo técnico aprovado sem autorização.
- A ficha deve ser intuitiva, profissional e confortável para consulta.

## 7. Decisões sobre o boneco anatômico

O boneco anatômico será um componente visual compartilhado futuramente pelas modalidades:

- Tomografia Computadorizada.
- Radiografia.
- Ressonância Magnética.
- Arco Cirúrgico.

A Mamografia não utilizará esse componente.

Decisões de interface:

- O boneco ficará oculto na tela de seleção de protocolos.
- O componente deverá ser reutilizável entre modalidades.
- A implementação funcional atual continua concentrada na TC.
- O desenvolvimento visual deverá priorizar anatomia, proporções e apresentação profissional.

A implementação do boneco ainda é uma etapa de desenvolvimento, não uma funcionalidade concluída.

## 8. Decisão estratégica: novo projeto

Foi decidido criar um novo projeto no StackBlitz, com estrutura mais organizada.

Essa decisão não representa o abandono nem o recomeço do RadSaber.

O novo projeto deverá:

- Reaproveitar o código já desenvolvido.
- Reaproveitar os dados e conteúdos existentes.
- Preservar as funcionalidades aprovadas.
- Respeitar as decisões de produto e identidade visual.
- Organizar melhor componentes, páginas, estilos, dados e navegação.
- Evitar a repetição dos problemas de organização acumulados no projeto atual.

O projeto original deverá permanecer preservado como referência e ponto de retorno.

## 9. Direção arquitetural para a nova versão

Estrutura de referência, sujeita a ajustes durante a migração:

```text
src/
├── app/
│   ├── App.tsx
│   └── navegacao.ts
├── components/
│   ├── layout/
│   ├── busca/
│   └── compartilhados/
├── pages/
│   ├── Inicio/
│   ├── Sobre/
│   ├── Bibliografia/
│   ├── Aprenda/
│   └── Tomografia/
├── data/
│   └── exames/
├── types/
├── utils/
└── styles/
    ├── tokens.css
    ├── reset.css
    ├── global.css
    ├── components/
    └── pages/
```

Essa organização é uma proposta inicial, não uma obrigação de implementar todas as pastas imediatamente.

A migração deverá ser gradual, testada e aprovada por etapas.

## 10. Próximas etapas possíveis

As duas frentes consideradas para a continuidade são:

**Frente A — Fichas técnicas**
- Ampliar o catálogo de exames.
- Desenvolver novas fichas.
- Melhorar a apresentação e a organização das informações.

**Frente B — Boneco anatômico**
- Definir sua apresentação visual.
- Desenvolver o componente anatômico.
- Planejar sua integração futura com as modalidades.

A escolha da próxima frente será feita antes de iniciar a implementação.

## 11. Registro de preservação

Em 28/11/2026, foi criado um checkpoint no Git:

```text
Commit: 696f4ea
Mensagem: chore: checkpoint da versao atual do RadSaber
Branch: main
Repositório remoto: origin
```

O commit foi enviado com sucesso ao GitHub.

**Situação da validação:** o checkpoint foi salvo e enviado, mas a execução de `npm run build` ainda está pendente.

## 12. Princípios de desenvolvimento

1. Preservar as funcionalidades já aprovadas.
2. Não modificar conteúdo técnico sem autorização.
3. Desenvolver uma etapa por vez.
4. Explicar cada alteração antes de executá-la.
5. Testar cada etapa antes de avançar.
6. Evitar refatorações desnecessárias.
7. Manter documentação atualizada.
8. Priorizar organização, usabilidade e qualidade profissional.
9. Não confundir reorganização arquitetural com reinício do produto.

---

**Registro oficial do estado do RadSaber em 28/11/2026.**