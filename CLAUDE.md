# CLAUDE.md

Este arquivo orienta o Claude Code ao trabalhar neste repositório.

## Sistema
Sistema Pijama (Difrangy Estoque): controle de estoque com leitura de código de barras para uma fábrica de pijamas. Controla produto acabado (pijamas, em unidades) e matéria-prima (rolos de tecido, em metros), com histórico de entradas e saídas. Uso interno: roda num computador da fábrica e é acessado pelo navegador na rede local (porta 5000, sem HTTPS).

## Stack
- Back-end: Python 3.10+, Flask 3, servido pelo Waitress.
- Banco: SQLite (`sqlite3`, SQL escrito à mão, sem ORM, modo WAL), arquivo `estoque.db`.
- Código de barras: python-barcode (Code128) + Pillow.
- Front-end: templates Jinja, CSS e JavaScript sem frameworks.
- Testes: `unittest` da biblioteca padrão.

## Comandos
- Instalar: `python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt`
- Subir: `python app.py` (http://localhost:5000)
- Testar: `python -m unittest -v` (cada teste usa banco temporário; não toca o `estoque.db` real)
- Migrar: não há ferramenta de migration; o esquema está em `schema.sql` e o banco é criado na primeira execução.
- Build: não se aplica (sem etapa de build no front-end).

## Arquitetura
- `app.py`: rotas, login e permissões por perfil.
- `banco.py`: acesso ao banco e regras de estoque (saldo negativo, arredondamento de metragem, códigos duplicados ou reservados).
- `usuarios.py`: cadastro de usuários e verificação de senha.
- `backup.py`: backup diário automático em `backups/` (guarda os 30 mais recentes).
- `exportacao.py`: CSV para Excel em português. `etiquetas.py`: imagem do código de barras.
- `templates/`, `static/`: páginas e assets. `testes/`: testes automatizados.
- `estoque.db`, `.chave_secreta` e `backups/` são gerados localmente, ficam fora do Git e não devem ser lidos nem compartilhados.

## Deploy
Não documentado (roda localmente num computador da fábrica com `python app.py`).

## Regras de trabalho
- Responder em português do Brasil, direto e sem explicação longa.
- Localizar código com grep antes de abrir arquivos grandes.
- Rodar os testes uma vez, no final da tarefa.
- Nunca ler nem alterar .env; nunca fazer commit ou push sem eu pedir.

## Como devolver resultados
- Toda resposta traz o resultado do que foi feito ou rodado, com a explicação do que significa.
- Quando houver erro, indicar exatamente onde está: arquivo e linha, o comando que falhou e a mensagem original.
- Explicar a causa em uma ou duas linhas e dizer o que foi corrigido ou o que falta corrigir.
- Fechar com o comando que confirma que está funcionando.

## Quando decidir sozinho e quando perguntar
- Decidir sozinho e registrar 1 linha no arquivo de decisões do projeto (se existir): nomes, organização do código, escolha entre opções equivalentes e correção de bug óbvio dentro do que foi pedido.
- Parar e perguntar antes de agir:
  - mudar regra de negócio ou cálculo;
  - migration que apaga ou altera dados existentes;
  - qualquer coisa que afete produção, deploy, commit ou push;
  - apagar arquivos;
  - adicionar dependência nova;
  - mexer fora do escopo pedido;
  - haver 2 ou mais caminhos com consequências diferentes.
- Ao perguntar: no máximo 3 opções, indicar a recomendada com o motivo em uma linha, e esperar minha resposta.

## Regras de negócio
- Antes de mexer em regra, cálculo, permissão ou fluxo, ler docs/REGRAS_DE_NEGOCIO.md.
- Se o código contradisser esse arquivo, parar e me avisar antes de agir.
- Quando uma regra mudar por pedido meu, atualizar o arquivo no mesmo trabalho.
