[![Yuri Alexander — Migração de dados com Python e SQL](images/saturno.webp)](https://yuyukiin.github.io/)

<p align="center">
  <a href="https://yuyukiin.github.io/"><strong>Portfólio</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/yuyu-alexander/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:yuricostamachado7@gmail.com">E-mail</a>
</p>

Trabalho com **migração de dados na GestãoDS** e curso Ciência da Computação na UFN, em Santa Maria (RS).

Mapeio campos entre sistemas, padronizo registros com **Python e pandas** e uso **SQL** para comparar os dados antes e depois de cada importação.

**Bancos de dados** · Firebird, SQL Server, MySQL e PostgreSQL  
**Em estudo** · MongoDB, Docker e AWS

## Projetos de dados

**[Fluxo](https://yuyukiin.github.io/fluxo/)** · Pix por município

Criei um painel para comparar os Pix pagos e recebidos em 5.571 municípios. Quando o Banco Central revisa um mês, posso reprocessar só esse período. A rotina em Python mantém os dados anteriores no SQLite se a nova carga falhar.

[Explorar Santa Maria](https://yuyukiin.github.io/fluxo/?cidade=4316907&mes=202611&tipo=todos) · [Pipeline](https://github.com/yuyukiin/yuyukiin.github.io/blob/main/fluxo/pipeline.py) · [Testes](https://github.com/yuyukiin/yuyukiin.github.io/blob/main/fluxo/test_pipeline.py)

**Schema Inspector** · TCC em andamento

Como descobrir quais tabelas se relacionam quando falta documentação? No meu TCC, analiso nomes, tipos de colunas, chaves e índices. Na simulação, troque o tipo de `pedidos.cliente_id` de `INT` para `DATE` e veja o que muda.

[Abrir simulação com tabelas fictícias](https://yuyukiin.github.io/schema-inspector/)

## Outras ferramentas

| Projeto | O que faz | Fonte |
| --- | --- | --- |
| [Sentinela](https://yuyukiin.github.io/sentinela/) | Sinaliza dados expostos em sites autorizados e mascara os valores. | [Ver código](https://github.com/yuyukiin/sentinela) |
| [Garimpo](https://yuyukiin.github.io/garimpo/) | Reúne mídias de uma página e permite escolher a qualidade. | [Ver código](https://github.com/yuyukiin/garimpo) |
| [Editor de PDF](https://yuyukiin.github.io/editor-pdf/) | Permite editar texto sem enviar o PDF a um servidor. | [Ver código](https://github.com/yuyukiin/editor-pdf) |

<sub>Saturno renderizado pelo [shader do portfólio](https://github.com/yuyukiin/yuyukiin.github.io/blob/main/orbita.js) com textura adaptada de [Solar System Scope](https://www.solarsystemscope.com/textures/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).</sub>
