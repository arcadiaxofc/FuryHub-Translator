# FuryHub-Translator

Ferramenta de tradução de mangás desenvolvida e mantida por **[arcadiaxofc](https://github.com/arcadiaxofc)**.

O projeto combina detecção de texto, OCR, tradução, remoção de texto e renderização para processar imagens de mangá em lote ou pela interface gráfica.

## Recursos

- Interface gráfica do MangaStudio
- Processamento local de uma ou várias imagens
- Detecção de texto em cenas de mangá
- OCR e tradução automática
- Remoção e substituição de texto
- Dicionários antes e depois da tradução
- Modos web, API e WebSocket
- Modelos configuráveis de detecção, OCR, tradução e inpainting

## Requisitos

- Python 3.12 ou superior
- Pip
- Git
- Um compilador C++ para algumas dependências
- GPU NVIDIA recomendada para processamento acelerado

## Instalação

Clone o repositório e crie um ambiente virtual:

```bash
git clone https://github.com/arcadiaxofc/FuryHub-Translator.git
cd FuryHub-Translator
python -m venv .venv
```

Ative o ambiente:

**Linux/macOS**

```bash
source .venv/bin/activate
```

**Windows**

```bat
.venv\Scripts\activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

## Interface gráfica

Abra o MangaStudio:

```bash
python MangaStudioMain.py
```

No Windows, o mesmo aplicativo pode ser iniciado pelo arquivo `MangaStudioMainRun.bat`.

## Uso em linha de comando

Traduza uma imagem:

```bash
python -m manga_translator -i caminho/da/imagem.png -d caminho/de/saida
```

Processamento em lote:

```bash
python -m manga_translator -i caminho/das/imagens -d caminho/de/saida
```

Consulte todas as opções disponíveis:

```bash
python -m manga_translator --help
```

## Interface web

Inicie o servidor web:

```bash
python -m manga_translator -m web
```

O servidor padrão usa a interface encontrada no diretório `front/`.

## Docker

Construa e execute o ambiente:

```bash
docker compose up --build
```

Arquivos de configuração e composição estão disponíveis na raiz do projeto.

## Configuração

As opções principais podem ser ajustadas por argumentos da linha de comando, arquivos JSON/TOML/YAML ou variáveis de ambiente.

Exemplos de configuração estão em `examples/`.

Algumas operações podem exigir chaves de API. Configure somente os provedores que serão usados, por exemplo:

```bash
export OPENAI_API_KEY="sua-chave"
export GEMINI_API_KEY="sua-chave"
export DEEPL_AUTH_KEY="sua-chave"
```

No Windows, use variáveis de ambiente do sistema ou crie um arquivo `.env` na raiz do projeto.

Os diretórios e arquivos principais são:

- `MangaStudioMain.py`: inicialização da interface gráfica
- `MangaStudio_Data/`: dados, temas, perfis e interface do MangaStudio
- `manga_translator/`: núcleo de tradução, OCR, detecção e renderização
- `server/`: servidor web e API
- `front/`: interface web
- `dict/`: dicionários de pré-tradução e pós-tradução
- `examples/`: exemplos de configuração
- `test/`: testes automatizados

## Testes

Execute os testes disponíveis:

```bash
pytest
```

## Licença

Este projeto está licenciado sob os termos da licença GNU GPL-3.0.
