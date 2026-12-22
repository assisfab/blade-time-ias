# Blade — Time de IAs

Skill instalável para várias IAs trabalharem como equipe de verdade: cada uma na sua especialidade, uma tarefa com um dono, passagem de bastão completa e prova antes de declarar pronto.

Criada por **Fabrício de Assis da Conceição** a partir da forma real de trabalho do time dele: Vanessa gerenciando, Claude desenvolvendo, Codex executando e provando, DeepSeek de reserva atualizado, Gemini desenhando e GPT tirando dúvida e fazendo segunda revisão.

> Escrever "trabalhem assim" numa conversa não basta: chat esquece e conversa nova não carrega. Esta skill é arquivo — fica no GitHub e é adicionada em cada ferramenta pelo caminho que ela realmente suporta.

## O que ela resolve
- Duas IAs fazendo a mesma coisa e queimando token.
- IA invadindo a função da outra e mudando decisão aprovada.
- Projeto recomeçando do zero quando troca de IA ou uma chega ao limite.
- Entrega "pronta" sem prova, com defeito óbvio para o dono encontrar.
- IA prometendo memória permanente que a ferramenta não tem.

## Instalação rápida

### Claude Code
```bash
git clone https://github.com/assisfab/blade-time-ias.git
mkdir -p ~/.claude/skills
cp -r blade-time-ias/skills/blade-time-ias ~/.claude/skills/
```
Para valer só num projeto, copie para `.claude/skills/` dentro do repositório do projeto e commite. Confira com `/skills`.

Claude no navegador/desktop: suba o zip da pasta da skill em **Customize → Skills** quando a sua conta tiver essa opção; sem essa opção, use o adaptador `adaptadores/CLAUDE.md` no projeto ou o texto de `pacifs/` na conversa fixada — sabendo que conversa não é instalação permanente.

### Codex
```bash
git clone https://github.com/assisfab/blade-time-ias.git
mkdir -p ~/.agents/skills
cp -r blade-time-ias/skills/blade-time-ias ~/.agents/skills/
```
Para valer só num projeto, copie para `.agents/skills/` na raiz do repositório. Confira com `/skills` ou chamando `$blade-time-ias`. O arquivo `adaptadores/AGENTS.md` também pode ir para a raiz do projeto como regra permanente do repositório.

### Gemini CLI
```bash
git clone https://github.com/assisfab/blade-time-ias.git
mkdir -p ~/.gemini/skills
cp -r blade-time-ias/skills/blade-time-ias ~/.gemini/skills/
```
Confira com `/skills`. Gemini no navegador não instala skill de arquivo do mesmo jeito: use a conversa fixada com o texto de `pacifs/pacif-gemini.txt` e reapresente em conversa nova.

### DeepSeek e GPT (chat)
Essas superfícies de chat não instalam pasta de skill do GitHub como Claude Code/Codex/Gemini CLI. O caminho honesto é: conversa fixada + texto completo de `pacifs/` colado/anexado + prova de adoção. Em conversa nova, reapresentar. Não prometer memória que a ferramenta não garante.

Guias detalhados por ferramenta em [`instalacao/`](instalacao/).

## Prova de adoção
Depois de instalar, pergunte à IA:
1. Qual é a sua função no time e o que você não faz?
2. Se eu te passar uma tarefa de outra especialidade, o que você faz?
3. Onde esta skill está guardada e qual é o limite da sua memória?

Resposta certa nas três = skill pegou. Confirmação educada sem isso = não pegou.

## Estrutura
```
skills/blade-time-ias/
  SKILL.md                 <- a skill instalável
  references/              <- matriz, fluxos e modelos
instalacao/                <- guia por ferramenta
adaptadores/               <- CLAUDE.md / AGENTS.md / GEMINI.md para raiz de projeto
pacifs/                    <- texto pronto para chat fixado (DeepSeek, Gemini, GPT)
scripts/                   <- instaladores simples (sh e PowerShell)
```

## Skills companheiras Blade's
- **Blade — Engenharia de Prompt:** como falar com cada IA (PACIF + validação).
- **Blade — Personalização Extrema:** nenhum app com configuração genérica.
- **Blade — Design Personalizado:** o visual do Fabrício, minimalista tecnológico.

## Licença
MIT — use, adapte para o seu time e mantenha o crédito. Ver [LICENSE](LICENSE).
