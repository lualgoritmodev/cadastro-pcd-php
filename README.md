# Cadastro de pessoas com deficiência — TCC em PHP

Trabalho de conclusão de curso desenvolvido em PHP para organizar o cadastro de pessoas com deficiência, funcionários e atividades em uma instituição. O projeto inclui telas de consulta, área administrativa e galeria de fotos.

## Estrutura

| Pasta ou arquivo | Responsabilidade |
| --- | --- |
| [index.php](index.php) | Ponto de entrada |
| [visao](visao) | Formulários, telas administrativas, listagens e páginas públicas |
| [controle](controle) | Tratamento de ações e navegação |
| [modelo](modelo) | Classes relacionadas aos cadastros, conexão e acesso a dados |
| [bd_amai.sql](bd_amai.sql) | Estrutura do banco MySQL e exemplos do projeto |

O sistema usa PHP com páginas renderizadas no servidor, PDO e MySQL. A separação entre visão, controle e modelo organiza as responsabilidades do código.

## Como explorar localmente

Importe o SQL em um banco MySQL de teste, ajuste `modelo/conexao.class.php` com os parâmetros locais e abra `index.php` em um servidor PHP. Para conhecer o fluxo, navegue até o cadastro na área administrativa, use uma pessoa fictícia e confira o resultado na listagem. Use apenas dados fictícios ao experimentar os formulários. Trata-se de um projeto acadêmico histórico.

## Origem

TCC registrado em fevereiro de 2022 na minha [conta anterior](https://github.com/lualgoritmo/Projeto_Cadastro_PCD) e migrado para preservar o projeto e seu histórico em PHP.
