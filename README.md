# Prog2-tp01-GroupII_Code99

# QUIZ LUSÍADA DE CONHECIMENTO

### Conhecimento, Estratégia e Trabalho em Equipa.

---

##  Sobre o Projecto

O **Quiz Lusíada de Conhecimento** é um projecto de desenvolvimento de software que tem como finalidade criar uma plataforma interactiva de perguntas e respostas, permitindo a participação de diferentes equipas num desafio de conhecimentos gerais.

O sistema permitirá o registo das equipas, a gestão dos seus integrantes e a realização de rondas de perguntas, nas quais cada equipa terá direito a responder a um total de **30 perguntas**.

O desempenho de cada equipa será determinado pelo número de respostas correctas. Quanto maior for a quantidade de respostas certas, maior será a pontuação e a possibilidade de alcançar a vitória.

O projecto será desenvolvido com base nos princípios da **Programação Orientada a Objectos (POO)**, procurando garantir organização, reutilização de código, modularidade, manutenção e facilidade de expansão.

---

##  Objectivos do Projecto

- Desenvolver uma aplicação funcional de perguntas e respostas.
- Permitir o registo e a gestão de equipas.
- Permitir o registo dos integrantes de cada equipa.
- Implementar um sistema de 30 perguntas por equipa.
- Validar automaticamente as respostas submetidas.
- Calcular e apresentar a pontuação de cada equipa.
- Criar uma classificação geral das equipas participantes.
- Aplicar os conceitos de Programação Orientada a Objectos.
- Desenvolver competências de programação e trabalho colaborativo.

---

##  Funcionamento do Sistema

O funcionamento do Quiz será organizado nas seguintes etapas:

1. **Registo das Equipas:** criação e identificação de cada equipa participante.
2. **Registo dos Integrantes:** associação dos membros à respectiva equipa.
3. **Início do Desafio:** disponibilização das perguntas para cada equipa.
4. **Resolução das Perguntas:** cada equipa terá direito a responder a 30 perguntas.
5. **Validação das Respostas:** o sistema verificará automaticamente se as respostas estão correctas.
6. **Contabilização dos Pontos:** cada resposta correcta contribuirá para a pontuação da equipa.
7. **Classificação Final:** apresentação dos resultados e identificação da equipa vencedora.

---

##  Regras do Quiz

| Critério | Regra |
|---|---|
| Participantes | Equipas registadas no sistema |
| Integrantes | Definidos pela organização |
| Perguntas | 30 por equipa |
| Respostas | Uma resposta por pergunta |
| Pontuação | Baseada nas respostas correctas |
| Classificação | Ordenada pela pontuação |
| Vencedor | Equipa com maior pontuação |

**Nota:** Os critérios de desempate, o tempo de resposta e a pontuação atribuída a cada pergunta serão definidos durante a implementação.

---

##  Tecnologias e Conceitos

O projecto terá como base os seguintes conceitos:

- Programação Orientada a Objectos (POO).
- Classes e Objectos.
- Construtor
- Encapsulamento.
- Herança.
- Sobreposição de métodos
- Polimorfismo
- Excepções Próprias
- 
---

##  Arquitectura Inicial do Sistema

A estrutura lógica será dividida em módulos independentes:

| Módulo | Responsabilidade |
|---|---|
| Equipa | Registo e gestão das equipas |
| Integrante | Gestão dos membros de cada equipa |
| Pergunta | Armazenamento e gestão das perguntas |
| Resposta | Registo e validação das respostas |
| Quiz | Controlo das rondas e perguntas |
| Pontuação | Cálculo dos resultados |
| Classificação | Organização do ranking final |

A arquitectura poderá ser expandida à medida que novas funcionalidades forem implementadas.

---

##  Equipa de Desenvolvimento

O projecto é desenvolvido por uma equipa de programadores com foco na aprendizagem contínua, colaboração e resolução de problemas.

### Liderança e Desenvolvimento

| Função | Desenvolvedor | Identificação |
|---|---|---|
| Head Developer | André T. Fernando | Blue_Ice99 |
| Sub-Head Developer | Adelino S. Sapalo | Super Papoite |
| Sub-Head Developer | Valdemar Da Cruz | — |

### Responsabilidades da Equipa

- **Head Developer:** coordenação técnica, arquitectura do sistema, distribuição de tarefas e acompanhamento do desenvolvimento.
- **Sub-Head Developers:** apoio à liderança, desenvolvimento de funcionalidades, revisão de código e acompanhamento das actividades.
- **Equipa de Desenvolvimento:** implementação, testes, documentação e resolução de problemas.

---

## Filosofia da Equipa

A nossa equipa acredita que os melhores resultados são alcançados através da colaboração, disciplina e aprendizagem constante.

### Os nossos princípios:

- **Sinergia:** trabalhar em conjunto para alcançar objectivos comuns.
- **Resolução de Problemas:** dividir problemas complexos em pequenas tarefas.
- **Foco:** manter a concentração nas prioridades do projecto.
- **Aprendizagem:** desenvolver competências através da prática.
- **Inovação:** procurar soluções eficientes e criativas.
- **Responsabilidade:** assumir compromissos e cumprir tarefas.
- **Partilha de Conhecimento:** aprender uns com os outros.
- **Evolução Contínua:** melhorar constantemente o código e os processos.

> "Grandes problemas tornam-se simples quando são divididos, compreendidos e resolvidos em equipa."

---

##  Estrutura Inicial do Repositório

O nome do projecto é o da competição, sem espaços nem acentos: `QuizConhecimento`.

```
prog2-tp01-grupoXX-casoA/
├── README.md
├── .gitignore              (modelo "VisualStudio" do GitHub)
├── docs/
│   ├── acordo-equipa.md
│   └── diagrama-classes.png
└── src/
    └── TacaFutebol/
        ├── TacaFutebol.csproj
        ├── Program.cs
        ├── Modelos/        (Pessoa, subclasses, Equipa, confronto)
        ├── Excecoes/       (CompeticaoException e subclasses)
        └── Servicos/       (Torneio, Campeonato ou Liga)
```

## Plano de Desenvolvimento

O desenvolvimento será dividido em etapas:

- [ ] Fase 1 — Planeamento e definição dos requisitos.
- [ ] Fase 2 — Modelação das classes e objectos.
- [ ] Fase 3 — Implementação do registo das equipas.
- [ ] Fase 4 — Implementação do registo dos integrantes.
- [ ] Fase 5 — Implementação do banco de perguntas.
- [ ] Fase 6 — Desenvolvimento do sistema de respostas.
- [ ] Fase 7 — Implementação da pontuação.
- [ ] Fase 8 — Desenvolvimento da classificação geral.
- [ ] Fase 9 — Testes e correcção de erros.
- [ ] Fase 10 — Documentação e versão final.

---

## Contribuição

A participação de todos os integrantes é fundamental para o sucesso do projecto.

Recomendações para contribuir:

1. Analisar as tarefas atribuídas.
2. Trabalhar em branches independentes.
3. Utilizar nomes claros para classes, métodos e variáveis.
4. Documentar as funcionalidades desenvolvidas.
5. Testar o código antes de submeter alterações.
6. Criar Pull Requests para revisão.
7. Evitar alterações directas na branch principal.

###  QUIZ LUSÍADA DE CONHECIMENTO

**Think. Learn. Code. Collaborate. Innovate.**

*Desenvolvido com conhecimento, construído em equipa.*

