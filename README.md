# Poke API

API REST em PHP para consultar, cadastrar, editar e excluir Pokémon, com telas de uso e documentação própria.

## Funcionalidades

- Operações completas com `GET`, `POST`, `PUT` e `DELETE`
- Filtros por nome, altura, peso, tipo, fraqueza, geração e região, que podem ser combinados
- Ordenação crescente ou decrescente
- Consultas parametrizadas e colunas de ordenação validadas
- Telas para consultar, adicionar, editar e excluir
- Documentação em HTML e PDF, com exemplos de requisição

## Tecnologias

PHP com MySQLi, MySQL, HTML, Tailwind CSS e JavaScript.

## Exemplos

| Requisição | Resultado |
|---|---|
| `GET api.php?id=1` | Busca pelo número |
| `GET api.php?nome=Pikachu` | Busca pelo nome |
| `GET api.php?fraquezas=Terra&geracao=1` | Combina filtros |
| `GET api.php?ordenar=nome&direcao=desc` | Ordena o resultado |

Mais exemplos em [`pokemon/examples`](pokemon/examples).

## Como rodar

Você precisa de um ambiente com PHP e MySQL, como o Laragon ou o XAMPP.

1. Clone o repositório e copie a pasta `pokemon` para a pasta pública do servidor (`www` ou `htdocs`):
   ```bash
   git clone https://github.com/muzaranho/poke-api.git
   ```
2. Crie um banco chamado `22092` e importe `pokemon/db/pokemon.sql`.
3. Se necessário, ajuste a conexão em `pokemon/bdconnecta.php`.
4. Abra `http://localhost/pokemon/`.

## Sobre o projeto

Trabalho em grupo, desenvolvido para estudar a construção de APIs. Não tem autenticação: use apenas em ambiente local.

## Autor

**Gabriel Muzaranho**, desenvolvedor full stack. [Portfólio](https://muzaranho.github.io/) | [LinkedIn](https://www.linkedin.com/in/muzaranho/)
