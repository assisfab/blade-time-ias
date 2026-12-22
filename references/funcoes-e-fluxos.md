# Blade — Time de IAs: funções, fluxos e modelos

## Matriz rápida — quem faz o quê

| Necessidade | Dono | Revisor | Prova mínima |
|---|---|---|---|
| Organizar, distribuir, juntar, cobrar | Vanessa | Fabrício | Estado registrado + próximo dono |
| Código de app, arquitetura, revisão profunda | Claude | Codex ou DeepSeek | Código completo + tabela de prova |
| Compilar, corrigir build, instalar autorizado, performance | Codex | Claude | Artefato + hash + captura/teste real |
| Claude no limite ou travado | DeepSeek | Claude quando voltar | Handoff completo + entrega revisável |
| Imagem, vídeo, poster, fundo, folha de assets | Gemini | Vanessa | Arte na proporção + referência comparada |
| Dúvida rápida, segunda revisão, ajuda no PC | GPT | Vanessa | Resposta conferida contra decisão fechada |
| Decisão de produto/visual/prioridade | Fabrício | Vanessa recomenda | Aprovação dele registrada |

## Fluxos por tipo de tarefa

### App novo ou tela nova
Vanessa inventaria e distribui → Gemini arte se precisar → Claude desenvolve com Personalização Extrema + Design Personalizado → Codex compila/revisa/prova → Fabrício aprova no aparelho → Vanessa registra estado.

### Bug
Vanessa registra sintoma e evidência → dono do código lê estado/log e acha causa raiz → uma correção por vez → Codex ou outra IA revisa → prova no aparelho → registrar causa e correção. Chute serial é proibido.

### Arte e vídeo
Vanessa monta prompt com referência real → Gemini cria → Vanessa confere rosto, proporção, texto e identidade → desenvolvimento integra → captura real comparada. Arte bonita fora da proporção é defeito, não entrega.

### Decisão grande
Vanessa monta multi-persona (desenvolvedor, designer, usuário, auditor, custo) → cada IA argumenta na especialidade → Vanessa sintetiza com recomendação → Fabrício decide → decisão registrada como fechada.

### Troca por limite de cota
Vanessa gera handoff completo → reserva assume com estado, prova e critério de pronto → quando a IA principal voltar, recebe handoff de volta. Ninguém recomeça do zero.

## Modelo de tarefa fechada (Vanessa → dono)
```
TAREFA — [projeto]
DONO: [IA] | REVISOR: [IA]
ENTREGÁVEL:
CONTEXTO E DECISÕES FECHADAS:
RESTRIÇÕES:
SKILLS APLICÁVEIS:
PROVA EXIGIDA:
CRITÉRIO DE PRONTO:
SE TRAVAR: devolver com causa, evidência e o que precisa — não inventar.
```

## Modelo de entrega (dono → Vanessa)
```
ENTREGA — [projeto/tarefa]
FEITO (item a item contra o pedido):
PROVA:
NÃO VERIFICADO:
RISCO/REVERSÃO:
PRÓXIMO DONO E PRÓXIMO PASSO:
```

## Anti-exemplos — o que esta skill proíbe
- "Mandei para todas as IAs fazerem o mesmo app e escolho o melhor" sem comparação pedida: sobreposição e token queimado.
- Gemini decidindo arquitetura, GPT reescrevendo código principal, DeepSeek mudando visual aprovado: invasão de função.
- "Guardei para sempre" numa ferramenta que só guarda a conversa: memória inventada.
- "Pronto" com prévia, compilação ou promessa no lugar de prova no aparelho.
- Handoff "continua daí" sem estado, prova, restrição e critério de pronto.
