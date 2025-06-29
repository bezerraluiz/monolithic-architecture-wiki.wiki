# []()1. Introdução

A arquitetura monolítica representa uma tradição estabelecida no desenvolvimento de software, na qual todos os componentes de uma aplicação são empacotados em uma única estrutura. simples, particularmente nas fases iniciais do desenvolvimento. Contudo, na medida em que as exigências e a complexidade aumentam, a arquitetura monolítica pode apresentar obstáculos que vão desde as dificuldades em manutenção até as limitações de escalabilidade e flexibilidade. Este artigo trata das características dessa arquitetura, cenários apropriados e benefícios que pode fornecer em certos contextos.


# []()2. Onde, quando e por que

A arquitetura monolítica é recomendada para projetos de menor porte e complexidade, onde há a centralização e integração das funcionalidades em um só sistema. Esse é chamado de monolítico porque seus componentes são executados em um único ambiente, reduzindo a complexidade de integração entre módulos e permite uma comunicação direta entre eles. Sendo relevante em sistemas empresariais e plataformas de e-commerce, onde a agilidade e a integração, em especial entre os processos de vendas, estoque e atendimento, são essenciais para garantir o fluxo contínuo das operações (Atlassian, 2023; IBM, 2024). Assim, no modelo monolítico tradicional, a implementação de novas funcionalidades é rápida e as equipes podem concentrar esforços em um único ambiente, reduzindo, com isso, os custos iniciais de desenvolvimento e oferecendo mais facilidade de controle de qualidade e teste.

As plataformas IBM e Atlassian enfatizam que essa abordagem é ideal em situações onde a centralização é um requisito para a eficiência e a rapidez de implementação. Além disso, esse tipo de arquitetura permite uma implantação unificada: uma única aplicação que abrange todo o sistema e é implantada como uma unidade, proporcionando maior facilidade de monitoramento e controle.

# []()3. Aplicação em um Sistema

No âmbito de um sistema de e-commerce, a arquitetura monolítica revela-se de fato bastante pertinente, já que todas as funcionalidades, como o catálogo de produtos, o gerenciamento de pedidos , os pagamentos e o atendimento ao cliente, trabalham dentro de um único sistema centralizado. Isso não apenas facilita muito o primeiro desenvolvimento e manutenção, mas também possibilita uma redução nas complexidades de comunicação entre módulos.

Por exemplo, ao implementar um novo módulo de análise de vendas, ele pode ser simplesmente incorporado na estrutura existente, em vez de se exigir integrações complexas. Este modelo é aplicado especialmente a e-commerces de médio porte e funciona tão bem que pode permitir que o sistema cresça consoante a demanda, em vez de grandes investimentos iniciais em infraestrutura ou servidores novos. Tal centralização torna a arquitetura monolítica uma opção sedutora para aqueles sistemas que buscam executar as ideias de forma a serem implantadas rapidamente e com manutenção simplificada (DigitalOcean, 2023; Mendes, 2021).

Entretanto, é importante considerar que à medida que o número de usuários e a complexidade do sistema aumentam, a escalabilidade e a capacidade de responder rapidamente a novas demandas podem se tornar limitadas em uma arquitetura monolítica. Assim, enquanto a arquitetura monolítica continua a ser viável e vantajosa em determinados cenários, é crucial avaliar o contexto e o escopo do projeto antes de optar por essa abordagem.

# []()4. Boas práticas

Embora apresente desvantagens, é possível otimizar o desenvolvimento da arquitetura ao adotar boas práticas que favorecem a eficiência e manutenção do código. A refatoração de "code smells" (sinais de código problemáticos) é um desses pontos, esses podem levar a problemas no ciclo de vida do software. Entre eles estão: Variáveis com nomes inadequados. A duplicação de código. Funções que realizam muitas tarefas. Funções com muitos parâmetros de entrada e saída. Variáveis globais. Variáveis mutáveis. Laços de repetição. Todos devem ser evitados para o desenvolvimento de um sistema mais compreensível e menos propenso a erros.

A implementação de testes automatizados, unitários, integração e sistema, também é crucial para garantir a qualidade do software. Detectando bugs precocemente, corrigindo problemas antes de ficarem significativos,reduzindo custo e manutenção. E servindo também como documentação. “A refatoração é uma ferramenta valiosa, mas não pode vir sozinha. Para a refatoração correta, é preciso de um conjunto sólido de testes para detectar erros inevitáveis. muitas das refatorações ainda precisarão ser verificadas por testes” (Fowler, M. (2018))

# []()5. Conclusão

A arquitetura monolítica, com sua abordagem centralizada, continua sendo válida para muitos projetos de software, especialmente aqueles de menor porte e complexidade. Sua capacidade de integrar todos os componentes em um único sistema facilita a implementação e o gerenciamento, proporcionando agilidade e eficiência em ambientes onde a centralização é fundamental. No entanto, à medida que as exigências crescem e a complexidade aumenta, essa arquitetura pode apresentar desafios significativos, como dificuldades de manutenção e limitações de escalabilidade. Para mitigar isso, é crucial adotar boas práticas, incluindo refatoração, testes e documentação. Assim, embora a arquitetura monolítica possa não ser ideal em todos os cenários, ela ainda é importante no ecossistema de desenvolvimento de software.

# []()6. Referências

Fowler, Martin. Refactoring Improving the Design of Existing Code. Second Edition. Disponível em: https://dl.ebooksworld.ir/motoman/Refactoring.Improving.the.Design.of.Existing.Code.2nd.edition.www.EBooksWorld.ir.pdf Acesso em: outubro. 2024.

Robert C., Martin. Clean Code A Handbook of Agile Software Craftsmanship. 2008. Acesso em: outubro. 2024. Pearson Education, Inc.

Harris, Chandler. Microsserviços versus arquitetura monolítica. Disponível em: https://www.atlassian.com/br/microservices/microservices-architecture/microservices-vs-monolith Acesso em: outubro. 2024.

Blinowski, Grzegorz. Ojdowska, Anna. Przybyłek, Adam. Monolithic vs. Microservice Architecture: A Performance and Scalability Evaluation Disponivel em: https://ieeexplore.ieee.org/document/9717259 Acesso em: outubro. 2024

Fowler, Martin. Software Architecture Guide. agosto. 2019 Disponível em: https://www.martinfowler.com/architecture/ Acesso em: outubro. 2024

Letaw, Lara. Monolith versus Microservice Architectures. Disponível em: https://open.oregonstate.education/setextbook/chapter/monolith-versus/ Acesso em: outubro. 2024.

Fowler, Martin. 3 junho 2015. Monolith First. agosto. 2019 Disponível em: https://martinfowler.com/bliki/MonolithFirst.html Acesso em: outubro. 2024

Davis, Angela. 9 outubro 2023 . Monolithic vs Microservices Architecture: Pros, Cons and Which to Choose. agosto. 2019 Disponível em: https://www.openlegacy.com/blog/monolithic-application Acesso em: outubro. 2024

Powell, Phill. What is monolithic architecture?. agosto. 2019 Disponível em: https://www.ibm.com/think/topics/monolithic-architecture Acesso em: outubro. 2024

Garnett, Alex. 24 maio 2022. Best Practices for Rearchitecting Monolithic Applications to Microservices. agosto. 2019 Disponível em: https://www.digitalocean.com/community/conceptual-articles/rearchitecting-monolithic-applications-to-microservices Acesso em: outubro. 2024