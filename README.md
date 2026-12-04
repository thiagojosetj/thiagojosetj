<div align="center">

# Thiago José Ribeiro de Queiroz

**Desenvolvimento back-end · Java, Spring Boot e PostgreSQL**

Estagiário de desenvolvimento de software no TST e estudante de Engenharia de Computação na UnB.

Busco uma vaga júnior em back-end Java/Spring ou full stack, em Brasília ou remoto.

[Projetos em destaque](#projetos-em-destaque) · [LinkedIn](https://www.linkedin.com/in/thiago-jose-tj/)

</div>

## Projetos em destaque

### 01 · Planejador de Carteira

**Java 21 · Spring Boot · PostgreSQL · React · TypeScript**

Simulador que distribui um aporte entre classes de ativos conforme as metas da carteira. O back-end calcula em centavos inteiros para que a soma feche exatamente com o valor informado. As carteiras salvas têm proteção contra edições concorrentes. Um teste de integração com PostgreSQL verifica que repetir a mesma compra não a registra duas vezes.

[Repositório](https://github.com/thiagojosetj/pagina-investimentos) · [Demo com dados fictícios](https://pagina-investimentos-demo.onrender.com/) · [Teste de integração](https://github.com/thiagojosetj/pagina-investimentos/blob/ca160605171b9ad02e9b2c0919ff51ff3c413ac7/backend/src/test/java/io/github/thiagojosetj/portfolio/holdings/application/PortfolioHoldingsServiceIntegrationTest.java#L340-L371)

[![Tela do simulador de aportes com o resultado de um aporte de R$ 500 distribuído entre classes de ativos](https://raw.githubusercontent.com/thiagojosetj/pagina-investimentos/main/docs/images/simulador-aportes.png)](https://github.com/thiagojosetj/pagina-investimentos#planejador-de-carteira)

*A demo não exige conta e não salva carteiras.*

### 02 · FlowGym

**Java · Android · Room / SQLite**

App de musculação que funciona sem conta e sem internet. Cada série confirmada é salva na hora para que o treino possa ser retomado mesmo se o Android encerrar o app. A ordenação de exercícios também funciona por menu, sem depender de arrastar.

[Repositório](https://github.com/thiagojosetj/flowgym)

### 03 · DevAgent

**Python · FastAPI · React · SQLite · Ollama**

Protótipo de agente de desenvolvimento local para Windows. Em ações que exigem aprovação, a execução pausa e grava o estado em SQLite para retomar depois da decisão, com nova validação. Feito para experimentação em projetos pessoais.

[Repositório](https://github.com/thiagojosetj/devagent)

## Experiência e tecnologias

No TST, atuo na manutenção e evolução de sistemas, com Java e Groovy no back-end, React na interface, consultas SQL em Oracle e revisão de mudanças no GitLab.

- **Back-end e dados:** Java, Spring Boot, Python, C,  APIs REST, PostgreSQL, Oracle e Flyway.
- **Testes e ferramentas:** JUnit, Testcontainers, Maven, Git, GitHub Actions e GitLab.
- **Interfaces:** React e TypeScript na web; Java no Android.

> **English:** I’m a software development intern at Brazil’s Superior Labor Court (TST) and a Computer Engineering student at the University of Brasília (UnB). At TST, I help maintain and improve internal applications, working with Java and Groovy on the back end, React on the front end, and Oracle SQL.
>
> In my personal projects, I build REST APIs and full-stack applications with Java, Spring Boot, PostgreSQL, and React/TypeScript. I’m especially interested in keeping data consistent when requests overlap or are retried. In my Portfolio Planner, for example, I use Testcontainers to verify against a real PostgreSQL instance that retrying a purchase doesn’t create a duplicate record.
>
> I’m open to junior Java back-end and full-stack roles in Brasília or remotely.
