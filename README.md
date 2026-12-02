# Análise do rebaixamento no Brasileirão

Projeto final de Mineração de Dados.

## Como executar

É necessário ter **Python 3.10 ou superior** e o arquivo `data/campeonato-brasileiro-full.csv` na pasta do projeto.

1. Abra um terminal na pasta do projeto e crie um ambiente virtual:

   ```bash
   python3 -m venv .venv
   ```

2. Ative o ambiente:

   ```bash
   # Linux ou macOS
   source .venv/bin/activate
   ```

   No Windows, usando PowerShell:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

3. Instale as dependências da análise e do Jupyter:

   ```bash
   python -m pip install -r requirements.txt notebook ipykernel
   ```

4. Inicie o Jupyter:

   ```bash
   python -m notebook
   ```

5. No navegador, abra `Analise_Rebaixamento_Brasileirao_2020_2025.ipynb` e execute as células em ordem. Mantenha o CSV na pasta `data/` para que o notebook o encontre.

## Modelo local com llama.cpp

A etapa da LLM usa a API do `llama.cpp` rodando localmente em Docker. Antes de executar a célula de integração no notebook, instale o Docker, o driver NVIDIA e o NVIDIA Container Toolkit, e obtenha um modelo GGUF compatível. O exemplo abaixo utiliza o arquivo `Ternary-Bonsai-2.5-27B-Q2_0.gguf` e requer GPU e memória suficientes para a configuração escolhida.

Na **primeira execução**, inicie o servidor:

```bash
docker run -d --name llama --gpus all \
  -p 127.0.0.1:8090:8080 \
  -v /your/model/directory:/models \
  ghcr.io/ggml-org/llama.cpp:server-cuda \
  -m /models/Ternary-Bonsai-2.5-27B-Q2_0.gguf \
  --host 0.0.0.0 --port 8080 --jinja \
  -c 49152 -ngl 99 -ctk q8_0 -ctv q8_0
```

Altere o caminho antes de `:/models` para a pasta que contém o arquivo GGUF no seu computador e, se necessário, altere o nome após `-m`. Aguarde o modelo carregar e confira o servidor com:

```bash
curl http://127.0.0.1:8090/health
```

Depois, execute o notebook localmente na mesma máquina. Ele consulta `http://127.0.0.1:8090/v1/models` para identificar o modelo carregado e envia o resumo para `/v1/chat/completions`, sem precisar de chave de API. Caso o servidor não esteja ativo, a célula apresentará um erro. Confira a resposta da LLM e salve o notebook com as saídas.

Se o servidor estiver em outro endereço, defina `LLAMA_CPP_URL` **antes de iniciar o Jupyter**, por exemplo:

```bash
export LLAMA_CPP_URL="http://127.0.0.1:8090"
```
