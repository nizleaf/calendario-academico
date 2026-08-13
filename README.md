# Alocador de Horários Acadêmicos (CALENDARIO)

Sistema web de agendamento e alocação de horários acadêmicos desenvolvido como Trabalho de Conclusão de Curso (TCC). A aplicação automatiza a distribuição e alocação de aulas com base na carga horária das disciplinas, restrições de turno e disponibilidade dos professores.

> **Nota sobre o Escopo do Projeto:** Este repositório é um projeto acadêmico colaborativo. Meu papel principal foi na **Arquitetura de Backend, Modelagem do Banco de Dados e Lógica Central de Alocação**. A interface de frontend foi desenvolvida utilizando Bootstrap e ferramentas de auxílio por IA.

---

## Funcionalidades e Lógica Central

- **Alocação Automatizada Inteligente:** Distribui as aulas em um calendário visual evitando conflitos de horários.
- **Realocação Dinâmica:** Permite o ajuste e a realocação manual das aulas agendadas a qualquer momento.
- **Gestão de Restrições e Recursos:**
  - **Cumprimento de Carga Horária:** Calcula e aloca automaticamente a quantidade de aulas até fechar a carga horária total da matéria.
  - **Regras de Turnos e Disponibilidade:** Mapeia as aulas em blocos de 4 horas (turnos), respeitando a disponibilidade informada por cada professor.
  - **Limite de Distribuição:** Garante o limite máximo de **1 aula por matéria por dia** para otimizar a distribuição do aprendizado.

---

## Entidades Principais do Sistema

O motor de backend opera sobre três entidades principais:
1. **Matérias (`materias`):** Armazena carga horária, metadados da disciplina e turno de destino.
2. **Professores (`professores`):** Armazena a disponibilidade dos docentes e as matérias associadas.
3. **Aulas (`aulas`):** Entidade gerada que representa uma sessão de aula de 4 horas alocada a uma matéria, professor e data do calendário.

---

## Tecnologias Utilizadas

- **Lógica de Backend:** PHP
- **Banco de Dados:** MySQL
- **Frontend / Interface:** HTML5, CSS3, JavaScript, Bootstrap

---

## Estrutura do Projeto

```text
CALENDARIO/
├── alocacao/       # Lógica central de agendamento e algoritmos de alocação
├── bd/             # Conexão com o banco de dados e scripts de consultas SQL
├── forms/          # Processamento de formulários e validação de dados
├── templates/      # Templates de layout e componentes visuais
├── css/            # Folhas de estilo
├── images/         # Arquivos estáticos e imagens
├── conexao.php     # Script de conexão com o banco de dados
├── createtables.php# Script de inicialização e criação do schema do banco
├── index.php       # Ponto de entrada da aplicação
└── navbar.php      # Componente global de navegação
