
## ✅ 1. Estrutura de pastas

Crie a pasta `.semgrep` na raiz do projeto, se ainda não existir, e coloque o arquivo `rules.yml` dentro dela:

```
/seu-projeto
  ├── .semgrep/
  │   └── rules.yml
  ├── src/
  ├── package.json
  └── ...
```

---

## ✅ 2. Instalar o Semgrep

Se ainda não tem o Semgrep instalado, você pode instalá-lo com:

```bash
pip install semgrep
```

Ou usando `brew` no macOS:

```bash
brew install semgrep
```

---

## ✅ 3. Rodar as regras

Execute o Semgrep apontando para seu arquivo de regras customizadas:

```bash
semgrep --config .semgrep/rules.yml
```

Você também pode especificar o diretório onde estão os arquivos de código (ex: `src/`):

```bash
semgrep --config .semgrep/rules.yml src/
```

---

## ✅ 4. Automatizar (CI/CD recomendado)

Adicione o Semgrep no seu pipeline (GitHub Actions, GitLab CI, etc.) para que essas regras rodem automaticamente a cada push ou pull request.

Exemplo com **GitHub Actions**:

```yaml
# .github/workflows/semgrep.yml
name: Semgrep

on:
  push:
    branches: [main]
  pull_request:

jobs:
  semgrep:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: returntocorp/semgrep-action@v1
        with:
          config: .semgrep/rules.yml
```

---

## ✅ 5. Dicas de manutenção

- Revise as regras periodicamente com base nos riscos do seu projeto.
- Aumente a cobertura com outras regras específicas (por exemplo, para o uso de `eval`, bibliotecas inseguras ou endpoints abertos).
- Combine com regras públicas do Semgrep se quiser ir além:

```bash
semgrep --config auto
```
