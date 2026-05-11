# TAP – Termo de Abertura de Projeto: API Backlog Social

| Versão | Data | Autor | Nota da Revisão |
| :--- | :--- | :--- | :--- |
| 1.0 | 11/05/2026 | Gustavo Vitor de Paula Souza | Criação da TAP |

## 1. Objetivos do Projeto
Desenvolver uma aplicação de rede social focada em jogos, onde os utilizadores podem gerir o seu backlog (lista de jogos), formar comunidades e interagir através de reviews técnicas sobre design de jogos (gameplay, arte e som), visando o aprendizado prático de arquitetura de sistemas e persistência de dados.

## 2. Justificativa do Projeto (Metas SMART)
* **S (Específico):** Criar uma API RESTful completa com autenticação JWT, integração com PostgreSQL via Prisma e documentação profissional.
* **M (Mensurável):** Concluir 100% dos requisitos listados no checklist de desenvolvimento e obter o deploy funcional.
* **A (Atingível):** Utilizar o stack tecnológico estudado (Node.js e TypeScript) para resolver um problema de interesse pessoal (Games).
* **R (Relevante):** Produzir um projeto "grande" para o portfólio, demonstrando competências técnicas de backend e competências de gestão aprendidas na ETEC.
* **T (Temporal):** Finalizar o desenvolvimento, testes e documentação num ciclo de 20 semanas.

## 3. Descrição do Projeto e Principais Requisitos
O projeto consiste numa ponte de comunicação (API) que permite:
* **Requisitos de Negócio:** Fomentar a análise crítica de design de jogos em vez de apenas notas genéricas.
* **Requisitos Funcionais:**
    * Autenticação de utilizadores (Registo/Login).
    * Sistema de Seguidores (Social Tracking).
    * CRUD de Backlog (Wishlist, Playing, Completed, Dropped).
    * Reviews com notas segmentadas para: **Gameplay, Arte e Som**.
* **Requisitos Não Funcionais:**
    * Base de dados relacional (PostgreSQL).
    * Segurança de dados com hashing de passwords.
    * Documentação de rotas via Postman.

## 4. Equipe do Projeto
* **Gerente do Projeto:** Gustavo Vitor de Paula Souza (Responsável por prazos e arquitetura).
* **Desenvolvedor Backend:** Gustavo Vitor (Execução do código e modelagem de dados).
* **Patrocinador (Sponsor):** Professores da ETEC/SENAI e Coordenação de curso.

## 5. Premissas e Restrições
* **Premissas:** * Disponibilidade de acesso à internet para deploy na nuvem.
    * Compatibilidade das ferramentas (Prisma, Node) com o hardware disponível.
* **Restrições:** * O projeto não deve gerar custos financeiros (uso de camadas gratuitas).
    * Uso obrigatório de PostgreSQL para persistência.

## 6. Entregáveis
* Diagrama Entidade-Relacionamento (DER).
* Código-fonte documentado no GitHub.
* Coleção do Postman com testes de integração.
* README detalhado com guia de instalação.

## 7. Marcos (Milestones)
| Marcos | Previsão |
| :--- | :--- |
| Conclusão da Modelagem de Dados e Configuração do Prisma | Semana 3 |
| Implementação de Autenticação e Gestão de Utilizadores | Semana 6 |
| Lógica de Reviews de Design e Relacionamentos Sociais | Semana 16 |
| Refinação de Erros, Documentação Final e Deploy | Semana 20 |

## 8. Riscos
* **Técnico:** Bloqueio de portas de rede (Firewall) em ambiente escolar dificultando a conexão com o banco de dados remoto.
* **Gestão de Tempo:** Conflito de prazos com as entregas do TCC de Administração e projetos do SENAI.
* **Infraestrutura:** Limitações nas quotas gratuitas (Free Tier) dos serviços de nuvem (Render/Prisma).

## 9. Fluxo de Caixa do Projeto
* **Principais Entradas:** R$ 0,00 (Projeto Educacional).
* **Principais Saídas:** R$ 0,00 (Utilização de software livre e gratuito).
* **Valor Presente Líquido (VPL):** Considerado de alto valor simbólico, medido pelo ganho de experiência técnica e aumento da empregabilidade do autor.