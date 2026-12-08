---
name: balangandan
description: Use when the user wants to connect Balangandan, consult their models, credits, projects or history, or generate and retrieve images, videos or audio through its MCP.
---

# Balangandan

Use a conexão MCP da conta do usuário. Instalar a skill não conecta a conta.
Use a URL de **Conexões MCP** do site e siga a referência do cliente:
[Claude](references/claude.md), [Codex](references/codex.md) ou
[Antigravity](references/antigravity.md).

Descubra as ferramentas e use os schemas anunciados pelo servidor. Não invente
modelos, custos ou parâmetros. Use o ID de projeto retornado por `projects`;
esclareça o destino se ele estiver ambíguo.

1. Antes de criar mídia, consulte `quote_generation` com o mesmo modelo e
   parâmetros da geração e confira `balance`. Gere só dentro do gasto
   autorizado; se faltar autorização ou a cotação exceder o limite, pergunte.
2. Uma geração intencional ganha um `request_id`. Guarde ID e parâmetros
   juntos. Se precisar repetir a chamada após timeout ou limite de
   concorrência, reutilize ambos. Com `submit_unconfirmed` consulte a tarefa
   conhecida ou `history`; nunca troque o ID para contornar a incerteza.
3. Acompanhe a mesma tarefa com `task_result` em intervalos moderados. Aceite,
   HTTP 200 ou `mirroring` não confirmam mídia disponível. `pending` pede nova
   consulta; `partial` já é terminal. Entregue os links assinados em
   `download_urls`, preservando slots e ordem. Se ainda estiver pendente,
   informe o ID e o estado real.

Se a conexão expirar, refaça OAuth no cliente. Se faltar permissão para gerar,
oriente o usuário a autorizar geração no site. Não peça tokens ou cookies no
chat nem os coloque em arquivos compartilhados.
