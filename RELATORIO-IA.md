# Registro de uso de IA — Projeto AutoPrime

**Data de atualização:** 02/12/2026

Este registro reúne três interações relevantes utilizadas no desenvolvimento e na tentativa de execução local do AutoPrime. Os resultados abaixo distinguem o que foi efetivamente verificado do que ainda está pendente.

## Interação 1 — estrutura inicial do projeto

**Prompt:**

> Crie um repositório, monte todo o projeto a respeito de uma concessionária. Eu vou criar o banco posteriormente com o usuário postgres. Crie todo o projeto estruturado com front-end relativamente bonito e com uma usabilidade boa.

**Resposta recebida:**

Foi proposta e criada uma aplicação de gerenciamento de concessionária com Flask e PostgreSQL, organizada em estrutura MVC. O escopo incluiu cadastro e gerenciamento de Marcas, Carros e Opcionais, relacionamentos entre essas entidades, envio de imagens dos veículos, painel inicial e geração de relatório PDF por marca.

**O que foi feito/testado:**

- A estrutura do projeto foi criada com aplicação Flask, modelos, controladores, formulários, templates, arquivos estáticos, configuração e migração inicial.
- Foi realizada uma verificação sintática dos arquivos Python com `python -m compileall -q`, sem apontamento de erro de sintaxe.
- A verificação sintática não comprova que todas as funcionalidades estejam operando. Naquele momento, o sistema ainda não havia sido executado com uma instância real do PostgreSQL, portanto os cadastros, relacionamentos, upload de imagens e relatórios ainda precisavam de teste integrado.

## Interação 2 — tentativa de execução local

**Prompt:**

> rodar o sistema local

**Resumo da resposta:**

Foram apresentados os passos para executar o projeto no Windows: criar e ativar um ambiente virtual, instalar as dependências do `requirements.txt`, configurar o arquivo `.env`, criar o banco PostgreSQL, aplicar as migrações com Flask-Migrate e iniciar a aplicação com `python run.py`.

**O que foi feito/testado e resultado:**

- O ambiente virtual `venv` foi criado e ativado pelo PowerShell.
- Foi executado `pip install -r requirements.txt`.
- A primeira tentativa de instalação falhou porque a versão fixada de `psycopg-binary` não estava disponível no índice consultado. A dependência foi alterada de `psycopg[binary]==3.2.9` para `psycopg[binary]==3.2.13`.
- Em uma nova tentativa, a instalação falhou ao compilar `Pillow==11.2.1`. A saída do instalador informou que essa versão não fornecia binários pré-compilados para o Python 3.14 e que a compilação local não encontrou a dependência `zlib`.
- Como a instalação não terminou, os comandos de migração e inicialização também não puderam ser validados. As mensagens `ModuleNotFoundError` ocorreram porque as dependências ainda não estavam instaladas corretamente.
- **Resultado:** o ambiente virtual foi ativado, mas a instalação completa e a execução do sistema ainda não foram concluídas. Não foi confirmado acesso ao PostgreSQL nem funcionamento no navegador.

## Interação 3 — incompatibilidade das dependências com o Python disponível

**Prompt:**

> não posso baixar outro python no pc

A interação ocorreu após a sugestão de instalar Python 3.12 para contornar a incompatibilidade observada no Pillow. O terminal também foi compartilhado para demonstrar as versões disponíveis.

**O que a IA sugeriu:**

Manter o Python 3.14 já instalado e ajustar as dependências do projeto: utilizar `psycopg[binary]==3.2.13` e substituir `Pillow==11.2.1` por `Pillow==13.0.0`. A orientação foi instalar o Pillow solicitando um pacote binário, evitando a compilação local.

**Como identifiquei e corrigi/validei:**

- O comando `py --list` mostrou que o computador possui Python 3.14 (64-bit) e Python 3.14 free-threaded (64-bit), sem uma instalação do Python 3.12.
- O ambiente virtual foi ativado novamente no diretório do projeto.
- A alteração de `psycopg` para a versão 3.2.13 já havia sido feita.
- A substituição do Pillow por 13.0.0 foi indicada, mas ainda não há registro de uma nova instalação concluída com essa alteração.
- **Resultado:** a solução foi encaminhada para manter o Python disponível no computador, mas permanece pendente de validação. Não se afirma que o Pillow foi instalado, que as dependências foram todas resolvidas ou que o sistema já está funcionando.

## Pendências para concluir a validação

1. Confirmar a versão utilizada pelo ambiente virtual com `python --version`.
2. Atualizar o `requirements.txt` e executar novamente `python -m pip install -r requirements.txt`, verificando se a instalação termina sem erros.
3. Testar os imports das dependências.
4. Configurar o `.env` com os dados locais do PostgreSQL, criar o banco e executar `flask --app run.py db upgrade`.
5. Iniciar com `python run.py` e testar no navegador os cadastros, relacionamentos, upload de imagens e geração de PDF.

> **Transparência:** até a data desta atualização, a estrutura do projeto foi criada e passou por verificação sintática, mas a instalação completa das dependências e a execução integrada com PostgreSQL ainda não foram comprovadas. Os testes pendentes devem ser realizados antes da entrega final.
