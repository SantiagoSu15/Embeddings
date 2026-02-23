# Project Title

Laboratorio sobre tokenización, ventanas deslizantes y construcción de embeddings para LLMs usando PyTorch y `tiktoken`, con el texto `the-verdict.txt` como corpus. El proyecto incluye un notebook base `lab2.ipynb` y un notebook `embeddings.ipynb` donde se implementan y analizan: token IDs, dataset para next-token prediction, embeddings de token y de posición, y un experimento sobre el efecto de `max_length` y `stride`.

## Getting Started


### Prerequisites


```
Python 3.10+ 
Jupyter Notebook o VS Code con extensión de Jupyter
pip
```


```
torch
tiktoken
```

### Installing

1)  Crear y activar un entorno virtual:

```
python -m venv .venv
.venv\Scripts\activate
```

2) Instalar dependencias:

```
pip install torch tiktoken notebook
```

3) Abrir y ejecutar los notebooks:

```
jupyter notebook
```


## Built With

* [PyTorch](https://pytorch.org/) - Tensores, `Dataset`/`DataLoader` y capas `nn.Embedding`
* [tiktoken](https://github.com/openai/tiktoken) - Tokenización BPE (encoding GPT-2)
* [Jupyter Notebook](https://jupyter.org/) - Entorno interactivo para experimentación


## Authors

**Santiago Suarez**


