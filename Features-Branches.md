# Resume Features Branches

Sur cette page, vous pouvez retrouver les références pour les topics des sections suivantes:
- [Features Branches](https://github.com/SafeTel/Contribution/wiki/Features-Branches#features-branches)
- [Convention de nommage](https://github.com/SafeTel/Contribution/wiki/Features-Branches#convention-de-nommage)

---

# Features Branches

**ATTENTION:** Cette page utilise les connaissances de [General Branches]().

Les branches Features sont des branches pour développer des features.

Ces branches sont destinées à être merge avec les branche PROD.

Voici un example d'architecture de repo:

<p align="center">
    <img src="https://github.com/SafeTel/Contribution/blob/master/images/feature_repo_arch.PNG" width="550">
</p>

Chaque feature doit être au stable et couverte par des tests.

---

# Convention de nommage

Les branches de feature ont une convention de nommage.

La convention se découpe de la manière suivante:

```
DEV_FORMAT_DE_RENDU/SUJET_DE_DEVLOPPEMENT
```

Dont voici quelques exemples:

```
Example: Implement login feature to the backend
Branch Name: Feature/Login

Example: Create a tool for transferring old account format to new format
Branch Name: Project/Transfer_Old_Accounts

Example: Create integration tests for backend
Branch Name: Tests/Integration_Tests
```

Dans le cas d'une feature, la variable DEV_FORMAT_DE_RENDU doit être "Feature".

Dans le cas d'un outil ou d'un sous projet, la variable DEV_FORMAT_DE_RENDU doit être "Project".

Dans le cas de tests, la variable DEV_FORMAT_DE_RENDU doit être "Tests".
