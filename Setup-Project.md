# Příprava prostředí pro CI workflow pro GitHub Actions

Níže najdete krok‑za‑krokem návod, jak si připravit prostředí pro CI workflow na GitHubu. Pro úpravy souborů můžete použít libovolné IDE či editor, například:

- **Visual Studio Code**  
- **IntelliJ IDEA**  
- **vim**, **nano** či jiný terminálový editor

---

## Postup

### 1. Zkopírujte si projekt z GitHubu

   ```bash
   git clone https://github.com/uzivatel/jmeno-repo.git
   ```

### 2. Otevřete projekt ve vašem editoru

  #### VS Code

    ```bash
    cd jmeno-repo
    code .
    ```

  #### V terminálu (VIM)

    ```bash
    cd jmeno-repo
    vim .
    ```
### 3. Příprava workflow souboru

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

6. **Pokračování: [Práce s YAML](Workflow-Guide)**