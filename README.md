# Perfis Socioeconômicos e Desempenho no ENEM

> Análise dos determinantes socioeconômicos do desempenho em matemática no ENEM 2023, com aprendizado de máquina supervisionado e não-supervisionado.

![Python](https://img.shields.io/badge/Python-3.13-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1.4-orange) ![Status](https://img.shields.io/badge/status-concluído-success)

**Disciplina:** TIC00195 — Aprendizado de Máquina · Instituto de Computação · UFF · 2026.1
**Autores:** Adriano de S. Gonçalves · Fabio D. Carneiro · Winicius B. Faquieri

---

## Sobre

Aplicamos os três paradigmas centrais de aprendizado de máquina — **regressão**, **classificação** e **agrupamento** — aos microdados públicos do ENEM 2023, sobre o mesmo conjunto de *features* e a mesma amostra estratificada. O foco é a **prova de matemática**, área tradicionalmente mais sensível ao gradiente socioeconômico.

### Pergunta de pesquisa

> *Quão bem características socioeconômicas e contextuais predizem o desempenho dos estudantes na prova de matemática do ENEM, e que perfis emergem de uma análise não-supervisionada das mesmas variáveis?*

---

## Principais achados

| Paradigma | Modelo vencedor | Métrica | Resultado |
|---|---|---|---:|
| Regressão | XGBoost | R² | **0,37** |
| Classificação | LightGBM | F1-macro | **0,70** (AUC = 0,82) |
| Agrupamento | K-means (k=4) | — | **4 perfis** com gap de 160 pts |

- Os três paradigmas convergem nos mesmos sinais: **renda familiar, escolaridade dos pais, tipo de escola**.
- O viés do classificador se concentra no perfil **público + pobre** (C0, recall 9,6%) — não em "escola pública" como um todo.
- Mitigação via `class_weight='balanced'` reduz a disparidade pela metade (razão privada/pública: 4,9× → 1,9×).

---

## Estrutura do repositório

```
enem-ml-perfis/
├── dados/               # Dados brutos, intermediários, processados
│   ├── raw/             # ZIP do INEP (não versionado)
│   ├── interim/         # CSV extraído
│   └── processed/       # Amostra 30k, splits, modelos
└── experimentos/        # Notebooks numerados 01–07
    └── notebooks/
```

---

## Como reproduzir

### Pré-requisitos

- Python 3.13+
- Memória: ~8 GB (para o CSV bruto do INEP, ~1,7 GB)
- Espaço em disco: ~10 GB (dados brutos + processados)

### Setup

```bash
git clone https://github.com/<usuario>/<repo>.git
cd <repo>
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate   # Windows
pip install -r requirements.txt
```

### Dados

1. Baixe os microdados do ENEM 2023 em https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enem
2. Coloque o ZIP em `dados/raw/`

### Execução

Rode os notebooks **na ordem numerada**:

```bash
jupyter notebook experimentos/notebooks/
```

| Notebook | Conteúdo | Tempo aprox. |
|---|---|---:|
| `01_amostragem.ipynb` | Amostra estratificada 30k | ~5 min |
| `02_eda.ipynb` | Análise exploratória | ~3 min |
| `03_preprocessamento.ipynb` | Splits, encoding, scaler | ~2 min |
| `04_regressao.ipynb` | 8 modelos de regressão | ~5 min |
| `05_classificacao.ipynb` | 8 modelos de classificação | ~5 min |
| `06_clustering.ipynb` | K-means, hierárquico, DBSCAN | ~10 min |
| `07_comparacao_paradigmas.ipynb` | Cruzamento cluster × erro | ~1 min |

**Reprodutibilidade:** semente fixa (`RANDOM_SEED=42`) em todas as operações; resultados são determinísticos.


---

## Citação

```bibtex
@misc{goncalves2026enem,
  author       = {Gonçalves, Adriano de S. and Carneiro, Fabio D. and Faquieri, Winicius B.},
  title        = {Perfis Socioeconômicos e Desempenho no ENEM:
                  Uma Análise com Machine Learning},
  year         = {2026},
  howpublished = {Trabalho final, TIC00195, Universidade Federal Fluminense}
}
```

---

## Agradecimentos

- INEP, pela disponibilização dos microdados do ENEM 2023.
- Profa. Taiane Coelho Ramos da disciplina TIC00195, pelo enquadramento metodológico.
- Trabalhos brasileiros precursores que inspiraram a abordagem: Stearns *et al.* (2017), Franco *et al.* (2020), Maretti *et al.* (2024), Peres *et al.* (2025).
