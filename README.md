# Template

Template-base para novos projetos.

## Estrutura

```text
.
├── data/
├── notebooks/
├── reports/
│   └── figures/
├── src/
├── .gitignore
├── README.md
└── requirements.txt
```

## Como começar

1. Crie o ambiente virtual:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

2. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

3. Coloque dados brutos em `data/`, análises interativas em `notebooks/` e código reutilizável em `src/`.

## Dependências

As dependências do projeto devem ser registradas em `requirements.txt`.