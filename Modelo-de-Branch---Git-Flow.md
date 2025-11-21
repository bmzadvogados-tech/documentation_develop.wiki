# Git Flow

O **Git Flow** é um modelo de branching (ramificação) para Git criado para organizar o desenvolvimento de software de forma clara, previsível e colaborativa. Ele define como e quando criar branches, como integrá-los e como gerenciar releases, correções e novas funcionalidades.

É amplamente utilizado por equipes que trabalham com ciclos estruturados de releases.

---

# 1. Conceito Geral

O Git Flow estabelece um conjunto de branches principais e branches auxiliares. Cada tipo de branch tem uma função específica dentro do ciclo de desenvolvimento.

### **Branches Principais**

* **main (ou master)**: Contém o código de produção. Cada commit aqui representa uma versão estável.
* **develop**: Contém o código da próxima versão. Aqui entram as funcionalidades prontas para serem integradas.

### **Branches Auxiliares**

* **feature/**: Usados para desenvolver novas funcionalidades.
* **release/**: Criados para preparar uma nova versão estável.
* **hotfix/**: Usados para corrigir problemas críticos diretamente em produção.

---

# 2. Fluxo de Trabalho

## **2.1. Desenvolvimento de Funcionalidades (feature)**

1. Criar um branch a partir de `develop`:

   ```bash
   git checkout develop
   git checkout -b feature/nome-da-feature
   ```
2. Desenvolver a funcionalidade.
3. Quando estiver pronto, fazer merge de volta para `develop`:

   ```bash
   git checkout develop
   git merge feature/nome-da-feature
   ```
4. Deletar o branch da feature (opcional):

   ```bash
   git branch -d feature/nome-da-feature
   ```

---

## **2.2. Preparação de uma Release (release)**

1. Criar um branch de release a partir de `develop`:

   ```bash
   git checkout develop
   git checkout -b release/1.0.0
   ```
2. Ajustar versão, corrigir bugs menores.
3. Fazer merge para `main` quando estiver pronto para lançar:

   ```bash
   git checkout main
   git merge release/1.0.0
   ```
4. Criar tag da versão:

   ```bash
   git tag -a 1.0.0 -m "Release 1.0.0"
   ```
5. Fazer merge para `develop` para garantir que correções estejam incluídas:

   ```bash
   git checkout develop
   git merge release/1.0.0
   ```

---

## **2.3. Correções Urgentes (hotfix)**

1. Criar branch a partir de `main`:

   ```bash
   git checkout main
   git checkout -b hotfix/1.0.1
   ```
2. Corrigir o bug.
3. Merge para `main`:

   ```bash
   git checkout main
   git merge hotfix/1.0.1
   ```
4. Criar tag da correção:

   ```bash
   git tag -a 1.0.1 -m "Hotfix 1.0.1"
   ```
5. Merge para `develop` para manter tudo sincronizado:

   ```bash
   git checkout develop
   git merge hotfix/1.0.1
   ```

---

# 3. Jeito Certo de Usar o Git Flow

Para aproveitar o Git Flow corretamente, siga estas boas práticas:

### ✔ **Sempre crie features a partir de `develop`**

Evite usar `main` para desenvolvimento.

### ✔ **Faça commits claros e descritivos**

Isso facilita revisão e merge.

### ✔ **Evite deixar branches de release e feature muito longos**

Branches longos aumentam conflitos.

### ✔ **Finalize sempre release e hotfix com tag**

Tags garantem histórico organizado.

### ✔ **Nunca faça commits diretamente na branch `main`**

Apenas merges vindos de release ou hotfix.

### ✔ **Sempre sincronize `develop` após merges críticos**

Hotfixes precisam estar refletidos na branch de desenvolvimento.

---

Se quiser, posso adicionar diagramas, exemplos mais completos, comandos avançados, boas práticas específicas para sua equipe, ou até transformar essa página em um template oficial do seu repositório.

## Diagrama do Git Flow

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/c9dc8a52-d2cb-4bb3-93c0-b7441221d3f9" />

