# BiblioUnifor 📱📚

O **BiblioUnifor** é um sistema mobile integrado projetado para modernizar a experiência dos usuários da Biblioteca Central da Universidade de Fortaleza (Unifor). O aplicativo foi concebido para conectar de forma prática a comunidade universitária ao acervo e aos serviços oferecidos pela biblioteca, utilizando a conveniência tecnológica para simplificar a vida acadêmica e otimizar o tempo dos estudantes.

---

## 🎯 Objetivos do Projeto

### Objetivo Geral
Aplicar técnicas, métodos e boas práticas da Engenharia de Requisitos para especificar uma solução computacional mobile completa, alinhada a demandas institucionais e com foco em usabilidade, desempenho e segurança.

### Objetivos Específicos
* **Conectividade:** Centralizar o ecossistema de serviços da biblioteca na palma da mão do estudante.
* **Acessibilidade:** Oferecer consulta integrada ao acervo físico e digital de forma remota.
* **Autonomia:** Permitir o agendamento automatizado de salas de estudo e reservas de livros, reduzindo burocracias presenciais.
* **Interação Social:** Disponibilizar fóruns de discussão literária e espaços moderados para publicação de resenhas.
* **Conformidade Ética:** Garantir a proteção dos dados sensíveis dos usuários seguindo rigorosamente os princípios da LGPD.

---

## 🛠️ Stack Tecnológica e Arquitetura

O desenvolvimento técnico do aplicativo foi fundamentado nas seguintes ferramentas:
* **Linguagem:** Kotlin
* **Ambiente de Desenvolvimento (IDE):** Android Studio
* **Padrão Arquitetural:** MVVM (Model-View-ViewModel) para garantir escalabilidade, separação de conceitos e estabilidade.
* **Segurança:** Algoritmos de hash para criptografia de senhas institucionais e conformidade com a LGPD.

---

## ⚙️ Principais Funcionalidades Mapeadas

### Módulo do Aluno (Usuário)
* **Autenticação:** Login seguro via matrícula e senha institucional.
* **Mural de Notícias:** Carrossel interativo contendo avisos acadêmicos e atividades culturais.
* **Explorar Acervo:** Busca inteligente com filtros por categorias literárias e descrição detalhada das obras.
* **Empréstimos e Reservas:** Visualização do status das obras, aluguel direto ou entrada em fila de espera virtual.
* **Leitor Nativo de E-book:** Interface de leitura integrada com sumário interativo para consumo direto na plataforma.
* **Agendamento de Salas:** Visualização de grade de horários livres e reserva automatizada de blocos de estudo.

### Módulo do Administrador (Funcionário)
* **Gerenciamento do Catálogo:** Cadastro, edição e exclusão de livros do acervo (físico e e-books).
* **Gerenciamento de Sumário:** Organização e adição de capítulos para o leitor digital.
* **Gerenciamento de Notícias:** Interface para postar ou remover informativos do carrossel principal.

---

## 📐 Metodologia e Artefatos Obrigatórios Entregues

O projeto seguiu os princípios dos **Métodos Ágeis** e as fases normativas da Engenharia de Requisitos:

1. **Documento de Requisitos (SRS):** Especificação completa das regras de negócio, Requisitos Funcionais (RF) e Não-Funcionais (RNF).
2. **Estudo de Viabilidade:** Análise comparativa (Sistema Web vs. Sistema Mobile) avaliada sob as dimensões técnica, gerencial e operacional.
3. **Quadro de Acompanhamento no Trello:** Simulação e gerenciamento do fluxo de tarefas utilizando a metodologia visual Kanban.
4. **Modelagem UML Completa:**
   * **Diagrama de Casos de Uso:** Mapeamento de atores (Aluno/Administrador) e interações incluindo relações de `<<include>>` e `<<extend>>`.
   * **Diagrama de Classes:** Estrutura estática do domínio (atributos, operações e multiplicidades).
   * **Diagrama de Sequência:** Representação temporal das mensagens críticas do sistema.
   * **Diagrama de Atividades:** Fluxo de execução dos processos com raias de natação e nós de decisão.
   * **Diagrama de Estado:** Mapeia o ciclo de vida dinâmico da entidade **Livro (Obra)** no ecossistema do BiblioUnifor, ilustrando como o objeto altera a sua condição operacional em resposta às ações dos utilizadores e administradores.
5. **Protótipos de Interface:** Modelos progressivos de Baixa Fidelidade (wireframes) e Alta Fidelidade projetados e validados no Figma.

---

## 🚀 Instruções Básicas de Execução

Para executar o projeto BiblioUnifor localmente em sua máquina de desenvolvimento, siga os passos abaixo:

1. **Pré-requisitos:** Certifique-se de ter o **Android Studio** instalado e configurado em sua máquina.
2. **Clonar o Repositório:**
```bash
   git clone [https://github.com/carlosllevi/BiblioUnifor.git](https://github.com/carlosllevi/BiblioUnifor.git)
