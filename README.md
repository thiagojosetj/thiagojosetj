# Thiago José Ribeiro de Queiroz

Estagiário de desenvolvimento de software e estudante de Engenharia de Computação na Universidade de Brasília (UnB), com conclusão prevista para junho de 2028.

Busco a primeira vaga de **Desenvolvedor Júnior Backend (Java/Spring) ou Full Stack**, em Brasília ou remoto.

## Projetos

| Projeto | O que é | Stack | Estado |
|---|---|---|---|
| [**Planejador de Carteira**](https://github.com/thiagojosetj/pagina-investimentos) | Plataforma full stack que simula a distribuição de um aporte entre metas de alocação | Java 21, Spring Boot, Spring Security, PostgreSQL, Flyway, React, TypeScript | Simulador e carteiras salvas funcionando; [demo pública](https://pagina-investimentos-demo.onrender.com) |
| [**FlowGym**](https://github.com/thiagojosetj/flowgym) | Aplicativo Android offline-first para registrar treinos de musculação, sem conta e sem internet | Java, Android, SQLite | Ciclo completo de treino funcionando; em desenvolvimento ativo |
| [**shared-calendar**](https://github.com/thiagojosetj/shared-calendar) | Agenda compartilhada para grupos | Java 21, Spring Boot, Spring Security, PostgreSQL, React | Fundação e 7 decisões de arquitetura registradas; parado desde setembro |
| [**Goat Project**](https://thiagojosetj.github.io/Goat-Project-Pages/) | Dashboard da rede Bitcoin e estimador de taxas, projeto final em equipe | Python, Streamlit | Concluído |

## O que esses repositórios provam

**Planejador de Carteira.** Dinheiro em centavos inteiros, nunca ponto flutuante, com rateio pelo método dos maiores restos e desempate determinístico — a soma fecha exata por construção, não por sorte. Erros saem em `application/problem+json` com um código estável, para o cliente decidir pelo código e não pelo texto da mensagem. Edição concorrente protegida por versionamento otimista, com HTTP 409 em caso de conflito. O Flyway é o dono do schema e o Hibernate apenas valida.

São **134 métodos de teste no backend** e **80 no frontend**, incluindo integração contra um PostgreSQL real via Testcontainers. A CI roda no GitHub Actions em três jobs, com as actions fixadas por SHA e Dependabot para Maven, npm e Actions.

A demo pública é um recorte: visão geral e simulador com dados sintéticos, **sem login e sem persistência**. Ela roda em hospedagem gratuita, então o primeiro acesso leva cerca de 30 segundos para o servidor acordar.

**FlowGym.** 174 arquivos Java e **196 métodos de teste**. Cada série confirmada vai para o banco na hora: o treino em andamento sobrevive à rotação de tela e à morte do processo. A reordenação de exercícios funciona por arrastar e soltar e também por menu, para ser operável pelo TalkBack.

## No estágio

Manutenção e evolução de sistemas corporativos: Java e Groovy sobre Spring Boot, APIs REST e GraphQL, front-end em React, investigação de dados em Oracle com SQL e DBeaver, e o dia a dia de Git/GitLab, Maven e CI/CD.

## Contato

[LinkedIn](https://www.linkedin.com/in/thiago-jose-tj/) · Brasília, DF
