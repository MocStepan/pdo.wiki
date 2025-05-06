# Příprava prostředí pro CI workflow pro GitHub Actions

Níže najdete krok‑za‑krokem návod, jak si připravit prostředí pro CI workflow na GitHubu. Pro úpravy souborů můžete použít libovolné IDE či editor, například:

- **Visual Studio Code**  
- **IntelliJ IDEA**  
- **vim**, **nano** či jiný terminálový editor

**Je potřeba mít vytvořený repozitář na GitHubu**

---

## Postup

### 1. Otevřete si terminál
### 2. Zkopírujte si projekt z GitHubu
```
git clone https://github.com/uzivatel/jmeno-repo.git
```

### 3. Otevřete projekt ve vašem editoru

#### VS Code
```
cd jmeno-repo
code .
```

#### V terminálu (VIM)
```
cd jmeno-repo
vim .
```

### 4. Příprava workflow souboru

1. **V kořenovém adresáři repozitáře** vytvořte složku `.github` (pokud ještě neexistuje).  
2. **Uvnitř `.github`** vytvořte podsložku `workflows`.  
3. **Do složky `workflows`** vytvořte soubor `ci.yaml` (nebo jiný název s příponou `.yml`/`.yaml`).

```
jmeno-repo/
└── .github/
    └── workflows/
        └── ci.yaml
```

---

### **Pokračování: [Práce s YAML](Workflow-Guide)**