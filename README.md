# Painel de Mangás

Projeto independente para traduzir capítulos de mangá de um jeito simples: você coloca pastas de imagens ou arquivos `.zip` numa pasta, marca os capítulos, escolhe o tradutor e lê o resultado no próprio navegador, no PC ou no celular.

Ele foi inspirado em outros projetos de código aberto e depois melhorado e adaptado para vários aparelhos, com painel próprio, instaladores, leitor integrado e uma versão leve para celular.

## Versões

| Versão | Para quê | Peso |
|---|---|---|
| **PC (Windows e Linux)** | Traduz os capítulos no próprio computador, com ou sem placa de vídeo. Também roda no macOS e no WSL. | Completa (instala o motor de tradução) |
| **Termux (Android)** | Versão leve para celular: abre o painel, lista, lê e baixa capítulos. A tradução é feita pelo PC ou pelo Colab, e o celular só serve de tela. | Leve (só Python, sem baixar o motor) |
| **Google Colab** | Traduz na nuvem e gera um link para abrir no celular. | Nada instalado |

## Recursos

- Traduz com **Groq**, **Gemini** ou **DeepL**, para português (Brasil), inglês ou espanhol.
- Fila de capítulos, barra de andamento e log em tempo real.
- Leitor integrado e download de cada capítulo em `.zip`.
- Detecta sozinho a placa de vídeo (NVIDIA, AMD, Intel ou Apple); sem ela, usa o processador.
- Ajuste que evita textos gigantes e sem sentido dentro dos balões (`gpt_config_mangas.yaml` e `ajustes_tamanho_traducao.py`).
- Versão para Google Colab (`painel_mangas_colab.ipynb`) com link para abrir no celular.
- Janela opcional para PC, o Manga Translation Studio (`MangaStudioMain.py`).

## Requisitos

- Python 3.12 ou mais novo.
- Git e um compilador C++ (para instalar o `pydensecrf`).
- Uma chave de pelo menos um tradutor: [Groq](https://console.groq.com/), [Gemini](https://aistudio.google.com/) ou [DeepL](https://www.deepl.com/pro-api).
- Placa de vídeo é opcional.

## Instalação e uso

| Sistema | Instalar (uma vez) | Abrir o painel |
|---|---|---|
| Windows | `instalar.bat` | `INICIAR_PAINEL.bat` |
| Linux / WSL | `bash instalar.sh` | `bash iniciar_painel.sh` |
| macOS | `bash instalar.sh` | `INICIAR_PAINEL.command` ou `bash iniciar_painel.sh` |
| Termux (Android) | `bash instalar_termux.sh` | `bash iniciar_painel.sh` |

1. Baixe o projeto.
2. Rode o instalador do seu sistema. Ele cria o ambiente `venv`, instala as dependências e cria o arquivo `.env`.
3. Abra o `.env` e preencha a chave do tradutor que for usar.
4. Abra o painel; o navegador abre sozinho.
5. Coloque os capítulos em **Downloads/Mangas** (pastas com imagens ou `.zip`), marque, escolha as opções e clique em **Traduzir selecionados**.
6. Os resultados ficam em **Downloads/Mangas_Traduzidos**.

Para conferir o que foi detectado (sistema, pastas, chaves e placa de vídeo): `python painel_mangas.py --diagnostico`.

## Usar no celular

1. **Celular como tela, PC traduzindo (recomendado).** No PC, abra o painel com `--rede` (`INICIAR_PAINEL.bat --rede` ou `bash iniciar_painel.sh --rede`). O terminal mostra um endereço como `http://192.168.0.10:8765`; abra-o no navegador do celular, na mesma rede Wi-Fi.
2. **Google Colab.** Abra `painel_mangas_colab.ipynb` no Colab, rode as células e use o link gerado.
3. **Versão leve no Termux.** Instale com `bash instalar_termux.sh` e abra com `bash iniciar_painel.sh`. Ela não baixa o motor de tradução: lista, lê e baixa capítulos já traduzidos. Para traduzir, use as opções 1 ou 2; o painel avisa na tela quando o aparelho não tem o motor.

> **Atenção:** com `--rede`, qualquer aparelho da rede que abrir o endereço consegue usar o painel e as suas chaves de API. Use só em rede de confiança.

## Configuração (arquivo `.env`)

O `.env.example` lista tudo. Resumo:

| Variável | Para que serve |
|---|---|
| `GROQ_API_KEY`, `GEMINI_API_KEY`, `DEEPL_AUTH_KEY` | Chaves dos tradutores |
| `MANGAS_DOWNLOADS` | Pasta base no lugar de Downloads |
| `MANGAS_ENTRADA`, `MANGAS_SAIDA` | Pastas de entrada e saída separadas |
| `PAINEL_PORTA` | Porta do painel (padrão 8765; se ocupada, usa a próxima) |
| `PAINEL_REDE=1` | Mesmo que `--rede` |
| `PAINEL_GPU=1` ou `0` | Força a placa de vídeo ligada ou desligada |
| `PAINEL_NAVEGADOR=0` | Não abre o navegador sozinho |

**Nunca publique o seu `.env`.** Ele já está no `.gitignore`.

## Placa de vídeo

- **NVIDIA no Windows:** o PyTorch padrão usa só o processador. Pegue o endereço do índice da sua versão de CUDA em <https://pytorch.org/get-started/locally/> e rode:
  ```
  set TORCH_INDEX_URL=ENDERECO
  instalar.bat
  ```
- **Linux:** o `instalar.sh` detecta NVIDIA e AMD (ROCm). Para forçar: `PAINEL_HARDWARE=cuda|rocm|xpu|cpu bash instalar.sh`.
- **macOS (Apple Silicon):** usa o Metal automaticamente.

## Problemas comuns

- **"Falta GROQ_API_KEY no arquivo .env":** preencha a chave no `.env` e reinicie o painel.
- **"Este aparelho não tem o motor de tradução":** o PyTorch não está instalado nesse aparelho. Rode o instalador ou use o painel de um PC/Colab pelo navegador do celular.
- **Termux sem acesso a Downloads:** rode `termux-setup-storage`, aceite a permissão e inicie o painel de novo.
- **Permissão negada ao rodar `.sh`:** rode com `bash nome_do_script.sh`.
- **Studio:** o Manga Translation Studio é só para PC; no Linux/macOS use `bash iniciar_studio.sh`.

## Licença

Distribuído sob a licença **GPL-3.0** (arquivo `LICENSE`). Ao usar, modificar ou compartilhar o projeto, mantenha o `LICENSE` e os avisos de autoria que já estão nos arquivos de código.
