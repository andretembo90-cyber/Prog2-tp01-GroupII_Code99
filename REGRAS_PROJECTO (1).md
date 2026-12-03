# Regras e Conceitos a seguir para concepção tp01_GroupII_Code99

## Tema do nosso trabalho

- **Caso C — Quiz Lusíada de Conhecimento.** Cada turma inscreve uma equipa de concorrentes; em cada partida duas equipas respondem a 30 perguntas, conduzidas por um apresentador.

No nosso caso (C), "marcados" e "sofridos" significam **respostas certas**, e o intervalo válido do resultado de cada equipa em cada partida é o das 30 perguntas.

---

## 4. Regras comuns aos quatro casos

- Cada equipa tem um nome (o da turma) e um número máximo de membros (ver tabela).
- Dentro de uma equipa não pode haver dois membros com o mesmo número (1 a 99).
- Cada confronto opõe duas equipas diferentes, tem um oficial e é registado **já com o resultado**. Cada valor do resultado tem de estar dentro do intervalo do caso.
- Vitória vale **3 pontos**, empate **1 ponto**, derrota **0 pontos**.
- A classificação mostra as equipas **ordenadas por pontos**, do maior para o menor. Em caso de empate, a ordem entre as equipas empatadas é livre.

"Marcados" e "sofridos" significam golos (casos A e D), pontos do júri (caso B) ou respostas certas (caso C).

---

## Conceitos de POO e onde aparecem no trabalho

| Conceito | Onde aparece no trabalho |
|---|---|
| Classes e objectos, construtores | Todas as classes; dados de teste criados no arranque |
| Encapsulamento | Atributos privados; a lista de membros só muda através de `AdicionarMembro(...)`; os pontos só mudam através de `RegistarResultado(...)` |
| Herança | As duas subclasses herdam nome e idade de `Pessoa` e chamam o construtor da classe base |
| Sobreposição de métodos | Cada subclasse sobrepõe `Funcao()` |
| Polimorfismo | A opção 6 percorre **uma única lista de `Pessoa`** e cada objecto apresenta-se à sua maneira |
| Excepções próprias | Hierarquia `CompeticaoException` com 3 subclasses, lançadas nas classes e apanhadas **só no menu** |

---

## 6. Modelo de classes

O modelo é o mesmo nos quatro casos; muda apenas o nome das classes (ver tabela da secção 3). Este é o **mínimo**: o grupo pode acrescentar atributos e métodos. Não se usam classes abstractas nem interfaces.

```
                Pessoa
                - nome, idade
                + Funcao() : string   (sobreposto nas subclasses)
                + ToString()
                    ▲
          ┌─────────┴──────────┐
       Membro                Oficial
  (Jogador, ...)          (Arbitro, ...)
  - numero                - 1 atributo
  - 1 atributo

Equipa ◇── Membro (0..máximo)      Confronto (Jogo, Debate, Partida)
- nome                             - equipa da casa, equipa visitante
- pontos, marcados, sofridos       - oficial
+ AdicionarMembro(...)             - resultado de cada equipa
+ RegistarResultado(m, s)

Gestor (Torneio, Campeonato, Liga): listas de equipas, oficiais e confrontos

CompeticaoException
       ▲
 ├── EquipaCompletaException
 ├── (Membro)DuplicadoException
 └── ResultadoInvalidoException
```

---

## 7. Divisão do trabalho: um módulo por membro

Cada membro é **responsável** por um módulo: escreve-o, faz os commits correspondentes e defende-o individualmente. Todos devem conseguir explicar como o seu módulo se liga aos dos colegas.

| Módulo | Responsável | Classes (nomes do caso A entre parênteses) | Depende de |
|---|---|---|---|
| M1 — Pessoas | Membro 1 | `Pessoa`, Membro (`Jogador`), Oficial (`Arbitro`); método `CarregarDadosDeTeste()` | — |
| M2 — Equipas | Membro 2 | `Equipa`, `EquipaCompletaException`, (Membro)`DuplicadoException` | M1 |
| M3 — Confrontos | Membro 3 | Confronto (`Jogo`), `ResultadoInvalidoException`; actualização de pontos, marcados e sofridos | M1, M2 |
| M4 — Gestão e menu | Membro 4 | Gestor (`Torneio`), classificação, `CompeticaoException`, `Program`/`Main` com o menu e os `try/catch` | Todos |

**Grupos de 3 estudantes:** o Membro 3 fica com M3 e com a classificação; o menu é construído pelos três, cada um escreve as opções que usam o seu módulo.

---

## Plano de trabalho sugerido

| Semana | O que fazer |
|---|---|
| 30 Nov – 06 Dez | Sorteio do caso, reunião de arranque, acordo da equipa, diagrama de classes, criação do repositório e esqueleto (classes vazias que compilam) |
| 07 – 13 Dez | Cada membro programa o seu módulo (atenção: prova parcelar nesta semana) |
| 14 – 20 Dez | Integração: menu, dados de teste, excepções a funcionar em conjunto |
| 21 Dez – 01 Jan | Pausa. Quem quiser, corrige pequenos erros |
| 04 – 10 Jan | Testes finais, README, revisão geral e **entrega até 10/01, 23h59** |

O histórico de commits é avaliado: commits distribuídos ao longo destas semanas valem mais do que tudo feito na última noite.
