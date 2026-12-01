[![arckhe-scroll-film-studio — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-scroll-film-studio/)

# Scroll-Film Studio

Uma skill para criar sites carckhetográficos em que a página inteira se comporta como um filme contínuo controlado pelo scroll.

> **Isto não é um template de site.** É uma skill: um pacote de instruções, referências e scripts que ensina um agente de IA a executar um processo especializado de ponta a ponta.

## 📖 Guia de uso

Guia completo, com visão geral e passo a passo: **https://linnoff88-dev.github.io/arckhe-scroll-film-studio/guia/**

## O que é uma skill?

Uma skill é uma pasta autocontida que amplia a capacidade de um agente como o Codex. O arquivo `SKILL.md` informa quando a skill deve ser acionada e descreve o fluxo de trabalho. Arquivos complementares fornecem conhecimento detalhado e automações reutilizáveis:

```text
skills/arckhe-scroll-film-studio/
├── SKILL.md          # gatilhos, decisões e processo principal
├── agents/           # metadados exibidos na interface do Codex
├── references/       # leis de movimento, continuidade e acabamento
└── scripts/          # montagem, validação, screenshots e geração encadeada
```

Ao receber um pedido como “crie um site carckhetográfico controlado pelo scroll”, o agente carrega esta skill, conduz uma entrevista curta, propõe conceitos criativos, define a direção visual, constrói o site e valida o resultado.

## O que esta skill faz

- Conduz o briefing e apresenta de dois a três conceitos nomeados antes da construção.
- Cria uma direção de arte própria para cada marca.
- Oferece dois caminhos de produção:
  - **Lane A — pure code:** GSAP, ScrollTrigger e Lenis, sem geração de vídeo.
  - **Lane B — carckhetic footage:** filme gerado em clipes encadeados, com continuidade verificada.
- Inclui gates para vetor de câmera, continuidade, copy, montagem e captura visual.
- Define requisitos de performance, acessibilidade, responsividade e acabamento.

## Instalação no Codex

Clone o repositório e conecte a pasta da skill ao diretório de skills do Codex:

```bash
git clone https://github.com/linnoff88-dev/arckhe-scroll-film-studio.git
mkdir -p ~/.codex/skills
ln -s "$(pwd)/arckhe-scroll-film-studio/skills/scroll-film-studio" \
  ~/.codex/skills/scroll-film-studio
```

Reinicie a sessão do Codex para que a nova skill seja descoberta.

## Como usar

Invoque a skill explicitamente:

```text
Use $scroll-film-studio para criar um site carckhetográfico contínuo
controlado pelo scroll para a minha marca.
```

Ou descreva naturalmente um pedido compatível:

```text
Quero um site premium de scrollytelling em uma tomada contínua.
```

A skill começa pelo briefing e, por padrão, oferece a modalidade pure code, que não exige contas ou créditos externos. A modalidade com footage só é usada quando você opta por ela e fornece acesso ao seu próprio mecanismo de geração de vídeo.

## Requisitos

Para a Lane A:

- navegador moderno;
- Node.js para os scripts de verificação;
- Chrome ou Chromium para capturas automatizadas.

Para a Lane B, além dos itens acima:

- FFmpeg;
- uma conta própria e créditos em um provedor compatível;
- credenciais configuradas localmente, nunca versionadas no repositório.

As dependências Node dos scripts ficam em `skills/arckhe-scroll-film-studio/scripts/package.json`.

## Estrutura técnica

| Caminho | Função |
|---|---|
| `SKILL.md` | Processo completo, gatilhos e regras de decisão |
| `references/engine.md` | Arquitetura de scroll, renderização e performance |
| `references/playbook.md` | Produção e encadeamento do filme carckhetográfico |
| `references/finishing.md` | Revisão visual, acessibilidade e acabamento |
| `scripts/vector-check.py` | Audita a direção de câmera do storyboard |
| `scripts/continuity-gate.sh` | Detecta quebras dentro dos clipes |
| `scripts/assemble.sh` | Monta e extrai os frames finais |
| `scripts/copy-gate.js` | Bloqueia copy metanarrativa e placeholders |
| `scripts/verify.js` | Captura e mede o comportamento da página |

## Segurança

O repositório não contém chaves. Para provedores externos, configure as credenciais apenas por variáveis de ambiente ou arquivos locais ignorados pelo Git.

## Licença

Ainda não definida.
