# FuryHub-Translator

Ferramenta para traduzir imagens de mangá, com processamento em lote, interface gráfica MangaStudio e servidor de API. Este repositório reúne o motor de tradução baseado no [Manga Image Translator](https://github.com/zyddnys/manga-image-translator) e a interface MangaStudio incluída no projeto.

**Manutenção desta distribuição:** [arcadiaxofc](https://github.com/arcadiaxofc).

## O que o projeto oferece

- Detecção de texto, OCR, tradução, remoção de texto e renderização de imagens.
- Processamento local de imagens individuais ou pastas.
- Interface gráfica MangaStudio para organizar tarefas e configurações.
- Servidor HTTP com endpoints de tradução e documentação OpenAPI.
- Vários tradutores e configurações de modelos; as opções disponíveis podem ser consultadas com `config-help`.
- Dicionários de pré e pós-tradução, configurações de tradução e opções de GPU.

## Requisitos

- Python 3.12 ou superior.
- Git.
- Compilador C/C++ para dependências que precisam ser compiladas, incluindo `pydensecrf`.
- Espaço em disco e memória suficientes para as dependências e modelos de IA.
- GPU compatível é opcional. O uso de CUDA, ROCm ou aceleração Apple depende da instalação compatível do PyTorch e do sistema.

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

**Windows (PowerShell)**

```powershell
.\.venv\Scripts\Activate.ps1
```

Atualize o instalador de pacotes e instale as dependências:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Para a interface gráfica MangaStudio, instale também o PySide6:

```bash
python -m pip install PySide6
```

> A instalação das dependências de IA pode demorar e variar conforme sistema operacional, versão do Python e hardware. Se a instalação do `pydensecrf` falhar, confira se há um compilador C/C++ instalado. Para GPU, instale uma versão do PyTorch compatível com o seu hardware seguindo as instruções oficiais do PyTorch.

## Tradução pelo terminal

Ative o ambiente virtual antes de executar os comandos. Para traduzir uma pasta de imagens:

```bash
python -m manga_translator local -i ./Manga -o ./Manga-traduzido
```

Também é possível fornecer uma ou mais imagens:

```bash
python -m manga_translator local -i ./pagina-01.png ./pagina-02.png -o ./resultado
```

Use `--use-gpu` quando o PyTorch instalado oferecer aceleração compatível:

```bash
python -m manga_translator --use-gpu local -i ./Manga -o ./Manga-traduzido
```

Para ver as opções do modo local e dos demais comandos:

```bash
python -m manga_translator --help
python -m manga_translator local --help
```

Para consultar o esquema completo das configurações:

```bash
python -m manga_translator config-help
```

As configurações também podem ser fornecidas por arquivo com `--config-file`. Consulte `examples/` e o esquema `config-help` para os nomes e valores suportados pela versão instalada.

## Interface gráfica MangaStudio

Com o ambiente virtual ativado e o PySide6 instalado, inicie a interface na raiz do repositório:

```bash
python MangaStudioMain.py
```

O MangaStudio permite organizar tarefas, configurar parâmetros de tradução e acompanhar o processamento. No Windows, `MangaStudioMainRun.bat` oferece modos normal e de depuração; ele espera encontrar o ambiente virtual no diretório `venv`.

## Servidor de API

Inicie o servidor local com:

```bash
python server/main.py --host 127.0.0.1 --port 8000
```

O servidor inicia um processo tradutor junto com a API. A documentação interativa fica em <http://127.0.0.1:8000/docs>. Para opções de GPU, dicionários e outras configurações do servidor:

```bash
python server/main.py --help
```

Por padrão, o servidor escuta apenas no próprio computador. Não o exponha à rede pública: os endpoints de tradução não devem ser considerados protegidos por autenticação. Se alterar o endereço de escuta para permitir acesso por outros dispositivos, faça isso somente em uma rede confiável e configure controles de acesso apropriados.

## Tradutores e chaves de API

Alguns tradutores exigem credenciais; outros podem usar serviços locais ou não exigir chave. As credenciais são lidas de variáveis de ambiente e de um arquivo `.env` na raiz. Há um modelo em `examples/Example.env`; copie-o para `.env` e preencha somente os serviços que pretende usar.

Exemplos de variáveis:

```dotenv
GROQ_API_KEY=
GEMINI_API_KEY=
DEEPL_AUTH_KEY=
OPENAI_API_KEY=
```

Não compartilhe nem publique o `.env`. Ele está incluído no `.gitignore`. Consulte `examples/Example.env` e `manga_translator/translators/keys.py` para a lista de variáveis reconhecidas.

## Termux e dispositivos móveis

**Termux não é uma plataforma de execução documentada ou testada por este repositório.** Não há instalador `instalar_termux.sh`, painel móvel `painel_mangas.py` ou modo leve para Android. O motor depende de bibliotecas de processamento de imagem e aprendizado de máquina que podem não estar disponíveis ou funcionar corretamente no Termux. A interface MangaStudio também é uma aplicação desktop baseada em PySide6.

Para uso local, utilize um computador compatível com os requisitos acima. O servidor de API pode ser acessado por um cliente configurado para ele, mas a exposição do serviço a outros dispositivos exige configuração de rede e controles de acesso; não habilite acesso externo em uma rede não confiável.

## Estrutura do repositório

- `manga_translator/`: motor, configurações, OCR, detecção, tradução e renderização.
- `MangaStudioMain.py` e `MangaStudio_Data/`: interface gráfica MangaStudio.
- `server/`: servidor HTTP e endpoints de tradução.
- `front/`: código-fonte de uma interface web separada; consulte `front/README.md` para desenvolvimento.
- `examples/`, `dict/` e `MangaStudio_Data/`: exemplos, dicionários e dados de configuração.
- `test/`: testes automatizados.

## Origem, licença e redistribuição

O motor deste projeto deriva do [Manga Image Translator](https://github.com/zyddnys/manga-image-translator). A licença e os avisos de autoria aplicáveis estão no arquivo [`LICENSE`](LICENSE) e nos arquivos de origem. A manutenção desta distribuição por `arcadiaxofc` não altera a autoria de componentes preexistentes.

O projeto está sob a licença **GNU GPL-3.0**. Ela exige que redistribuições cumpram seus termos — incluindo manter a licença e os avisos aplicáveis — e também permite redistribuir o software, inclusive comercialmente, sob essas condições. Consulte o texto completo da licença antes de redistribuir ou vender cópias.

Este repositório é público. O GitHub disponibiliza automaticamente o código público para clonagem e pode gerar arquivos ZIP/TAR; um README ou arquivo no repositório não consegue bloquear esses downloads. Para restringir quem pode acessar ou baixar o código, é necessário tornar o repositório privado e controlar as permissões de acesso, o que também remove o acesso público.
