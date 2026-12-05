# Python 3.12 e ambiente virtual no macOS

Guia de instalação e atualização do Homebrew, instalação do Python 3.12 e substituição do ambiente virtual existente, sem remover o Python 3.15.

## 1. Instalar ou atualizar o Homebrew

Verifique se está instalado:

``` bash
brew --version
```

Se não estiver instalado, execute:

``` bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Se necessário, configure o PATH conforme a arquitetura do Mac. Verifique com `uname -m`.

**Apple Silicon (arm64), usando Zsh:**

``` bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

**Intel (x86_64), usando Zsh:**

``` bash
echo 'eval "$(/usr/local/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/usr/local/bin/brew shellenv)"
```

Execute apenas o bloco correspondente ao seu Mac, caso a configuração ainda não exista. Atualize o Homebrew:

``` bash
brew update
brew --version
```

## 2. Instalar ou atualizar o Python 3.12

``` bash
brew install python@3.12
```

Caso já esteja instalado, atualize-o com:

``` bash
brew upgrade python@3.12
```

Verifique a instalação:

``` bash
python3.12 --version
which python3.12
```

Se o comando não estiver no PATH, use o caminho explícito:

``` bash
"$(brew --prefix python@3.12)/bin/python3.12" --version
```

## 3. Substituir o ambiente virtual (.venv)

Abra o terminal na pasta do projeto. Confira a localização:

``` bash
pwd
ls -la
```

Se o ambiente virtual estiver ativo, desative-o:

``` bash
deactivate
```

Se já existir um `.venv`, faça um backup das dependências (opcional):

``` bash
.venv/bin/python -m pip freeze > requirements-backup.txt
```

Renomeie o ambiente antigo (certifique-se de que `.venv-old` ainda não existe):

``` bash
mv .venv .venv-old
```

Se não houver um `.venv` anterior, pule os passos de backup e renomeação.

Crie o novo ambiente explicitamente com Python 3.12:

``` bash
"$(brew --prefix python@3.12)/bin/python3.12" -m venv .venv
```

Ative e verifique:

``` bash
source .venv/bin/activate
python --version
which python
python -m pip --version
```

## 4. Instalar as bibliotecas

``` bash
python -m pip install --upgrade pip setuptools wheel
```

Apple Silicon:

``` bash
python -m pip install tensorflow numpy pandas matplotlib scikit-learn ipykernel
```

Intel (TensorFlow 2.16.2):

``` bash
python -m pip install tensorflow==2.16.2 numpy pandas matplotlib scikit-learn ipykernel
```

Execute apenas o comando correspondente à arquitetura do interpretador. Dependências antigas podem não ser compatíveis com Python 3.12; revise o backup antes de reinstalá-las.

## 5. Verificar a instalação

``` bash
python -m pip check
python -c "import sys; print(sys.version); print(sys.executable)"
python -c "import tensorflow as tf; print(tf.__version__); print(tf.add(10, 20).numpy())"
```

O último comando deve imprimir a versão do TensorFlow e o resultado 30.

## 6. Configurar o VS Code

Pressione `Cmd + Shift + P`, selecione `Python: Select Interpreter` e escolha `.venv/bin/python` (Python 3.12). Abra um novo terminal integrado.

## 7. Ativar e desativar nas próximas aulas

``` bash
source .venv/bin/activate
```

Para sair:

``` bash
deactivate
```

O ambiente antigo foi preservado como `.venv-old`. Para voltar a utilizá-lo, restaure seu nome original após desativar e renomear o novo ambiente. Não execute diretamente o ambiente antigo renomeado, pois ambientes virtuais podem conter caminhos absolutos.
