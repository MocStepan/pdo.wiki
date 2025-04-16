# Příprava prostředí pro CI workflow pro GitHub Actions

Níže najdete krok‑za‑krokem návod, jak si připravit prostředí pro CI workflow na GitHubu. Pro úpravy souborů můžete použít libovolné IDE či editor, například:

- **Visual Studio Code**  
- **IntelliJ IDEA**  
- **vim**, **nano** či jiný terminálový editor

Workflow musí být umístěné v kořenové složce vašeho repozitáře.

---

## Postup

1. **Zkopírujte si projekt z GitHubu**
   ```bash
   git clone https://github.com/uzivatel/jmeno-repo.git

2. **Otevřete projekt ve vašem editoru**
  - VS Code
    ```bash
    cd jmeno-repo
    code .
  - V terminálu (**VIM**)
    ```bash
    cd jmeno-repo
    vim .

3. Vytvořte v soubor .github v hlavním adresáři vašeho projektu
  ![image](https://github.com/user-attachments/assets/0f6ac36d-dc75-4e50-a203-06b465e64c09)

4. Do složky **.github** vytvořte složku **workflows**
  ![image](https://github.com/user-attachments/assets/f68baab9-19b6-414e-b7be-e54b8f9a8de5)

5. Vytvořte soubor **pull-request.yaml**
  ![image](https://github.com/user-attachments/assets/9f38a058-db03-4ede-9ae2-d2044ae94caa)

6. Závěr
 - proojekt je připravený pro implementaci CI na platformu GitHub Actions
 - Pokračování: [Práce s YAML](Workflow-Guide)







