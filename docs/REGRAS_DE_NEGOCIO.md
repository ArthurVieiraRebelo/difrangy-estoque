# Regras de negócio e gestão — Difrangy Estoque (Sistema Pijama)

## 1. Visão geral

- Controle de estoque com leitura de código de barras para uma fábrica de pijamas.
- Controla produto acabado (pijamas, em unidades) e matéria-prima (rolos de tecido, em metros).
- Toda entrada e saída vira uma linha no histórico, com quem fez e por quê.
- Usado pelos funcionários (operadores) e pelo responsável do estoque (administrador), no navegador da rede local.

## 2. Perfis e permissões

| Ação | Operador | Admin | Onde |
|---|---|---|---|
| Entrar, ver painel, listas, histórico, relatórios, exportar CSV, etiquetas | sim | sim | `app.py:73-97` (login exigido em tudo, exceto login e primeiro acesso) |
| Bipar entrada/saída (produção, venda, perda, corte) | sim | sim | `app.py:508-526`, `banco.py:558-619` |
| Motivo "Ajuste de inventário" | não | sim | `banco.py:68,576-577`; tela esconde em `banco.py:278-292`, `app.py:231-236` |
| Cadastrar pijama ou rolo | não | sim | `app.py:243,276` |
| Editar item, ativar/desativar | não | sim | `app.py:307,331` |
| Criar usuário, mudar perfil, ativar/desativar, redefinir senha | não | sim | `app.py:423-475` |
| Fazer e baixar backup | não | sim | `app.py:478-494` |
| Trocar a própria senha | sim | sim | `app.py:176-188`, `usuarios.py:114-120` |

- Perfis: `admin` e `operador`. `usuarios.py:24`, `schema.sql:34`.
- Ação de admin por outro perfil → 403 "Esta ação é só para administradores." `app.py:100-103,545-548`.
- Usuário desativado tem a sessão derrubada no próximo pedido. `app.py:84-88`.
- Sessão dura 12 h (um turno). `app.py:56`.
- Primeiro acesso: enquanto não houver nenhum usuário, a tela cria o primeiro admin. `app.py:154-173`.

## 3. Entidades principais

| Entidade | Representa | Campos com regra | Relações |
|---|---|---|---|
| `produtos` | Pijama (modelo + tamanho + cor) | `codigo` único, `quantidade` inteira ≥ 0, `ativo` | `movimentacoes.codigo_item` |
| `rolos_tecido` | Rolo de tecido | `codigo` `RL-000001` gerado do id, `metragem_atual` ≥ 0 (2 casas), `ativo` | `movimentacoes.codigo_item` |
| `movimentacoes` | Entrada ou saída | `tipo_item` (`produto`/`rolo`), `tipo` (`entrada`/`saida`), `quantidade` > 0, `motivo`, `usuario` (login), `data` | liga pelo código, sem FK |
| `usuarios` | Funcionário com acesso | `login` único (minúsculo), `senha_hash`, `perfil`, `ativo` | `movimentacoes.usuario` (texto) |

- Esquema: `schema.sql:1-38`. Colunas novas entram por `_adicionar_coluna_se_faltar`, sem apagar dados. `banco.py:180-200`.
- Não existe excluir pijama, rolo nem usuário: só desativar. `banco.py:541-555`, `usuarios.py:123-147`.

## 4. Regras de cálculo

| Regra | Como | Arredondamento | Onde |
|---|---|---|---|
| Saldo do pijama | `quantidade + entrada` ou `− saída`, só se o resultado for ≥ 0 | inteiro | `banco.py:584-593` |
| Saldo do rolo | `metragem_atual ± quantidade`, só se ≥ 0 | `ROUND(…, 2)` no SQL | `banco.py:594-598` |
| Quantidade digitada | aceita vírgula ou ponto; pijama inteiro; rolo 2 casas | `round(n, 2)` | `banco.py:248-275` |
| Código do pijama (se não digitado) | `PJ-<3 letras modelo>-<3 tamanho>-<2 cor>`, sem acento, maiúsculo | — | `banco.py:209-222` |
| Código do rolo | `RL-` + id com 6 dígitos | — | `banco.py:487-513` |
| Estoque baixo | pijama ativo com `quantidade ≤ 5`; rolo ativo com `0 < metragem ≤ 3` | — | `banco.py:30-31,399-428,622-637` |
| Painel | soma unidades, SKUs, rolos e metros só de itens ativos; rolos só com saldo > 0 | metros 2 casas | `banco.py:399-428` |
| Consumo de tecido por mês | soma das saídas de rolo com motivo `corte`, por mês, tecido e cor | 2 casas | `banco.py:640-654` |
| Vendas por mês | soma das saídas de pijama com motivo `venda`, por mês e modelo | inteiro | `banco.py:657-668` |

- A conferência do saldo e a alteração são um comando só (`UPDATE … WHERE saldo + variação ≥ 0`), para dois computadores não tirarem a última unidade ao mesmo tempo. `banco.py:581-604`.
- O banco também bloqueia saldo negativo por `CHECK`. `schema.sql:7,16`.

## 5. Validações e restrições

| Regra | Mensagem | Onde |
|---|---|---|
| Código obrigatório, até 30 caracteres, só letras, números e hífen | "Informe um código." / "Código muito longo (máximo 30 caracteres)." / "Código inválido: X. Use só letras, números e hífen." | `banco.py:225-235` |
| Código `RL-` reservado a rolos | "Códigos começando com RL- são reservados para rolos de tecido." | `banco.py:463-465` |
| Código de pijama repetido | "Já existe um pijama com o código X. Digite outro código." | `banco.py:478-481` |
| Texto obrigatório, até 60 caracteres | "Preencha o campo X." / "O campo X pode ter no máximo 60 caracteres." | `banco.py:238-245` |
| Quantidade válida, > 0, ≤ 100.000; pijama inteiro | "Quantidade inválida: 'X'." / "Pijama é contado em unidades inteiras." / "A quantidade precisa ser maior que zero." / "Quantidade muito alta (X). Confira o que foi digitado." | `banco.py:34,248-275` |
| Saída maior que o saldo | "Estoque insuficiente — saldo atual de X: N unidade" | `banco.py:602-605` |
| Item desativado não aceita bipe | "Descrição (X) está desativado." | `banco.py:570-571`, `app.py:503-504` |
| Código não cadastrado | "Código X não encontrado." | `banco.py:568-569`, `app.py:501-502` |
| Motivo fora da lista do item/tipo | "Motivo inválido para este item." | `banco.py:55-66,574-575` |
| Ajuste por operador | "Só o administrador pode registrar 'Ajuste de inventário'." | `banco.py:576-577` |
| Login: 3 a 30 caracteres, sem acento, letras, números, ponto ou _ | "O login deve ter de 3 a 30 caracteres." / "Use no login só letras sem acento, números, ponto ou _." | `usuarios.py:34-41` |
| Senha com pelo menos 6 caracteres | "A senha precisa ter pelo menos 6 caracteres." | `usuarios.py:25,44-47` |
| Login repetido | "Já existe um usuário com o login 'X'." | `usuarios.py:101-102` |
| Login ou senha errados | "Login ou senha incorretos." | `app.py:143` |
| Troca da própria senha | "A senha atual está errada." / "A nova senha e a confirmação não são iguais." | `usuarios.py:116-119` |
| Admin não se desativa nem tira o próprio admin | "Você não pode desativar nem tirar o seu próprio acesso de administrador." | `usuarios.py:139-140` |
| Sempre um admin ativo | "É preciso ter pelo menos um administrador ativo." | `usuarios.py:141-142` |
| Sessão expirada na API | 401 "Sua sessão expirou. Entre de novo no sistema." | `app.py:94-96` |
| Código e quantidade do item não mudam na edição | — (só modelo, tamanho, cor / tecido, cor) | `banco.py:516-538` |

## 6. Fluxos de gestão

Cadastro de pijama (admin):
1. Informa modelo, tamanho, cor, quantidade inicial e, se quiser, o código.
2. Sem código, o sistema gera `PJ-…`. Com quantidade > 0, grava entrada `estoque_inicial`.
3. Tela mostra a etiqueta para imprimir. `banco.py:446-484`, `app.py:239-269`.

Cadastro de rolo (admin):
1. Informa tipo de tecido, cor e metragem (> 0).
2. Sistema gera `RL-000001` e grava entrada `rolo_novo`. Etiqueta para colar no rolo. `banco.py:487-513`, `app.py:272-297`.

Bipagem (operador ou admin):
1. Lê o código; a tela consulta `/api/item/<codigo>` e mostra o item e o saldo.
2. Escolhe entrada ou saída, quantidade e motivo permitido.
3. `/api/movimentar` valida, atualiza o saldo e grava a movimentação com o login. `app.py:497-526`.

| Item | Entrada | Saída |
|---|---|---|
| Pijama | Produção, Ajuste* | Venda, Perda/defeito, Ajuste* |
| Rolo | Ajuste* | Corte de tecido, Perda/defeito, Ajuste* |

\* só admin. `banco.py:55-68`.

Desativar item (admin): some do painel e não aceita bipe; histórico continua. `banco.py:541-555`.

Relatórios e exportação: estoque baixo, rolos acabando, consumo de tecido por mês, vendas por mês, histórico (filtro por código). CSV com `;`, vírgula decimal e BOM para o Excel. `app.py:353-418`, `exportacao.py:1-96`.

Painel: atualiza sozinho a cada 3 s. `static/js/painel.js:8`, `app.py:529-541`.

Usuários (admin): criar, mudar perfil, ativar/desativar, redefinir senha ("Passe a senha nova para o funcionário."). `app.py:432-475`.

## 7. Status e ciclo de vida

| Registro | Estados | Quem muda |
|---|---|---|
| Pijama / rolo | ativo ↔ desativado | Admin. `banco.py:541-555` |
| Rolo | com saldo → zerado (sai do painel, continua na lista) | Bipagem. `banco.py:348-356` |
| Movimentação | gravada; não se edita nem apaga | — |
| Usuário | ativo ↔ desativado; perfil operador ↔ admin | Admin, com as travas da seção 5. `usuarios.py:123-147` |

## 8. Rotinas automáticas

| Rotina | Quando | Onde |
|---|---|---|
| Backup do `estoque.db` (API de backup do SQLite) em `backups/` | thread confere de hora em hora; faz um por dia | `backup.py:24-96` |
| Retenção | mantém os 30 mais recentes; apaga o resto após cada backup | `backup.py:25,71-73` |
| Backup manual | botão na Administração | `app.py:478-482` |
| Criação/ajuste do banco | na subida do `app.py` | `app.py:62`, `banco.py:122-200` |

- O backup automático só liga quando o sistema sobe por `python app.py`. `app.py:575-576`.

## 9. Integrações e infraestrutura

- Flask 3 servido pelo Waitress, 8 threads, `0.0.0.0:5000`, sem HTTPS, rede local. `app.py:35,586`.
- SQLite em modo WAL (`estoque.db`). `banco.py:82-92,126-128`.
- Chave da sessão em `.chave_secreta`, gerada localmente. `app.py:38-55`.
- Etiquetas Code128 (python-barcode + Pillow). `etiquetas.py`.
- Sem serviços externos. Deploy não documentado (roda num computador da fábrica).

## 10. O que nunca mudar sem me perguntar

- Bloqueio de saldo negativo (SQL e `CHECK`) e o `UPDATE` condicional atômico.
- Arredondamento de metros (2 casas) e pijama só inteiro.
- Lista de motivos e quem pode usar "Ajuste de inventário".
- Formato e prefixo dos códigos (`PJ-`, `RL-`): já estão impressos nas etiquetas.
- Não editar código nem saldo fora de movimentação; não apagar movimentações, itens ou usuários.
- Travas de "sempre um admin ativo".
- `estoque.db`, `.chave_secreta` e `backups/` (dados reais da fábrica).
- Retenção de 30 backups.

## 11. Comportamentos atuais a revisar

1. `banco.py:55-68` — entrada em rolo só tem o motivo "Ajuste", restrito ao admin; o operador não registra entrada em rolo.
2. `backup.py:24` — os backups são gravados em `backups/`, na mesma pasta do sistema, salvo se `ESTOQUE_BACKUPS` apontar para outro lugar.
3. `app.py:59` — a sessão usa `SESSION_COOKIE_SAMESITE = "Lax"`; os formulários POST não têm token CSRF (não há ocorrência de `csrf` em `app.py` nem em `templates/`).
4. `banco.py:209-222` — o código automático usa 3 letras do modelo, 3 do tamanho e 2 da cor; cores com as mesmas 2 primeiras letras (ex.: "Azul" e "Azul-claro") geram o mesmo código e o segundo cadastro é recusado (`banco.py:478-481`).
5. `usuarios.py:25` — senha mínima de 6 caracteres; `app.py:132-145` não limita tentativas de login.
6. `banco.py:399-412` — no painel, pijama com saldo 0 conta como baixo (`quantidade <= 5`); rolo só entra na conta se `metragem_atual > 0`.
7. `banco.py:640-668` — os relatórios mensais somam só saídas com motivo `corte` (tecido) e `venda` (pijama); perdas e ajustes não entram.
8. `app.py:575-576` — o backup automático é ligado no bloco `if __name__ == "__main__"`; só roda quando o sistema é iniciado por `python app.py`.
9. Computador, sistema operacional e forma de atualização na fábrica: não consta no repositório.
