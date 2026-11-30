# Cinema

**Disciplina:** POO - Programação Orientada a Objetos  
**Semestre:** 2º

## Visão geral
Aplicação de console em Java para gerenciar filmes e sessões de um cinema e simular a venda de ingressos. O usuário navega por menus para consultar e editar filmes, vender ingressos nas sessões e ver o preço e a arrecadação do cinema.

## Objetivo
Praticar classes, objetos, encapsulamento, sobrecarga de construtores e de métodos e atributos estáticos, com um programa dividido em três classes.

## Funcionalidades
- Consultar os dados de um filme: título, duração, classificação etária, categoria e sinopse
- Alterar a categoria e a sinopse de um filme
- Consultar os detalhes de uma sessão: filme, horários de início e término, capacidade e arrecadação
- Vender ingressos integrais ou com meia-entrada
- Verificar a classificação etária e a disponibilidade de lugares antes de cada venda
- Consultar e alterar o preço integral do ingresso
- Consultar o total de ingressos vendidos e a arrecadação de todas as sessões

## Regras de negócio
**Ingressos**

| Tipo | Valor | Exigência |
|---|---|---|
| Integral | Preço integral (padrão R$ 20,00) | Idade do espectador |
| Meia-entrada | 50% do preço integral | Idade e número de documento comprobatório |

- A venda é recusada quando a idade é negativa, o documento não é informado (meia-entrada), a idade é menor que a classificação do filme ou não há lugares disponíveis.
- O preço integral é único para todas as sessões e só aceita valores positivos.
- Horário de término = horário de início + duração do filme.

**Filmes**
- Categorias aceitas: Ação, Aventura, Comédia, Drama e Terror (sem diferenciar maiúsculas de minúsculas). A categoria padrão é Ação.
- Duração zero ou negativa vira 90 minutos; classificação `0` significa "Livre".
- A sinopse inicial é "Não informada".

**Dados iniciais**

| Filme | Duração | Categoria | Classificação |
|---|---|---|---|
| Gente grande | 102 min | Comédia | 12 anos |
| Homem aranha: Um novo dia | 150 min | Ação | 12 anos |
| O rei leão | 112 min | Ação (padrão) | Livre |

| Sessão | Filme | Início | Capacidade |
|---|---|---|---|
| SO1 | Gente grande | 15:00 | 100 |
| SO2 | Gente grande | 19:00 | 50 (padrão) |
| SO3 | Homem aranha: Um novo dia | 14:00 | 105 |
| SO4 | Homem aranha: Um novo dia | 18:00 | 50 (padrão) |
| SO5 | O rei leão | 16:30 | 92 |

## Tecnologias e conceitos
- Java 11 ou superior (usa `String.isBlank()`)
- Classes, objetos e encapsulamento
- Sobrecarga de construtores (`Filme`, `Sessao`) e de método (`vendaIngre`)
- Atributo e métodos `static` (preço do ingresso)
- `LocalTime` para horários
- `Scanner`, `switch` e `do-while`

## Arquivos
| Arquivo | Descrição |
|---|---|
| [`src/Cinema.java`](./src/Cinema.java) | Menus, interação com o usuário e criação dos dados iniciais |
| [`src/Filme.java`](./src/Filme.java) | Dados do filme, categoria e verificação de idade mínima |
| [`src/Sessao.java`](./src/Sessao.java) | Sessão, venda de ingressos, capacidade e arrecadação |

## Como rodar

**Requisitos:** JDK 11 ou superior

1. Na raiz do repositório, acesse a pasta do projeto:
   ```bash
   cd 2-semestre/POO/atividades-em-dupla/cinema
   ```
2. Compile:
   ```bash
   javac -d out src/*.java
   ```
3. Execute:
   ```bash
   java -cp out Cinema
   ```

## Limitações conhecidas
- Filmes e sessões são fixos no código (3 filmes e 5 sessões) e os dados ficam só em memória.
- A idade é apenas informada pelo atendente, e a meia-entrada aceita qualquer documento não vazio.
- Digitar texto onde se espera número encerra o programa com erro (`Scanner.nextInt()` sem tratamento).
- A sinopse e o título não são validados contra texto vazio.

## Colaboradores
- Breno Ferreira Santos Borges — [@brenofsb](https://github.com/brenofsb)
- Yan Barreto Guedes Vieira — [@Yan-Barreto](https://github.com/Yan-Barreto)
