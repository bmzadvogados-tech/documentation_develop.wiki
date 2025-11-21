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

# 4. Snippets Úteis – Git e Git Flow

## Criar uma Feature

```bash
git checkout develop
git pull
git checkout -b feature/nome-da-feature
```

## Finalizar uma Feature

```bash
git checkout develop
git pull
git merge feature/nome-da-feature
git branch -d feature/nome-da-feature
```

## Criar uma Release

```bash
git checkout develop
git pull
git checkout -b release/1.0.0
```

## Finalizar Release

```bash
git checkout main
git merge release/1.0.0
git tag -a 1.0.0 -m "Release 1.0.0"
git checkout develop
git merge release/1.0.0
git branch -d release/1.0.0
```

## Criar um Hotfix

```bash
git checkout main
git pull
git checkout -b hotfix/1.0.1
```

## Finalizar Hotfix

```bash
git checkout main
git merge hotfix/1.0.1
git tag -a 1.0.1 -m "Hotfix 1.0.1"
git checkout develop
git merge hotfix/1.0.1
git branch -d hotfix/1.0.1
```

## Resolver Conflitos

```bash
git status
git diff
# Edite os arquivos
git add .
git merge --continue
```

## Desfazer último commit (sem perder código)

```bash
git reset --soft HEAD~1
```

## Descartar alterações não commitadas

```bash
git restore .
```

## Atualizar Feature com Develop

```bash
git checkout feature/minha-feature
git fetch
git merge origin/develop
```

## Limpar branches locais já mergeados

```bash
git branch --merged | grep -v "main" | grep -v "develop" | xargs git branch -d
```

## Reverter um commit específico

```bash
git revert <hash>
```

## Ver histórico resumido

```bash
git log --oneline --graph --decorate --all
```

## Versionamento Semântico

MAJOR – quebra compatibilidade
MINOR – novas funcionalidades
PATCH – correções simples
