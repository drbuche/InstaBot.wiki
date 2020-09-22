# Tutorial de Instalação no Mac OSX

### Requisitos
- Python 3 com pip
- Scrapy
- Selenium
- Seu webdriver favorito (Recomendo usar Firefox)
- Mac OSX

### Inicialização
```sh
# Clone o repositório com o comando abaixo ou baixe diretamente clicando no botão verde escrito "CODE".
git clone https://github.com/drbuche/InstaBot.git

# Acessar a pasta clonada
cd InstaBot

# Atribuir permissões
chmod +x scrapy_twitter.py
chmod +x __main__.py
```

### Instalar Requisitos
**Nota: caso não tenha Python3 instalado, você pode utilizar o [Homebrew](https://brew.sh).**

```sh
# install python3 (caso não tenha)
brew install python@3.8

# Atenção: se você tiver python 2 instalado, talvez você precise utilize o pip3 ao invés do pip.
# Atualizando o pip para versão mais recente
pip install --upgrade pip
```
- Dependências

```sh
# Você pode usar esse comando para instalar todas as dependências automaticamente
# Abra o terminal dentro da pasta Instabot, que contem o arquivo 'requirements.txt' e digite o comando: 

sudo apt-get update

sudo apt install python-pip
sudo apt install python3-pip

pip install --upgrade pip
pip3 install --upgrade pip

pip install -r requirements.txt

pip3 install -r requirements.txt


```
- Caso tenha algum problema com a instalação automática, faça a instalação manual.

```sh
# Atenção: se você tiver python 2 instalado, talvez você precise utilize o pip3 ao invés do pip.
# Atualizando o pip para versão mais recente (opcional)
pip install --upgrade pip

# Instalando selenium
pip install selenium

# Instalando scrapy
pip install scrapy

# Instalando PyYAML
pip install PyYAML

# Instalando i18n
pip install python-i18n
```

---

### Instalação WebDriver

#### Firefox (recommended)
```sh
# Baixar firefox webdriver
wget https://github.com/mozilla/geckodriver/releases/download/v0.27.0/geckodriver-v0.27.0-linux64.tar.gz

# unzip the file
tar -xvf geckodriver-v0.27.0-linux64.tar.gz

# move the file to bin path
sudo mv geckodriver /usr/local/bin
```
#### Chrome
```sh
# Baixar firefox o chromedriver
wget https://chromedriver.storage.googleapis.com/86.0.4240.22/chromedriver_linux64.zip

# unzip o arquivo
unzip chromedriver_linux64.zip

# Mover o arquivo para pasta bin
sudo mv chromedriver /usr/local/bin

```


### Instalação WebDriver - Para outras versões do navegador.

  - Baixe o Webdriver referente ao navegador: [Chrome](https://chromedriver.chromium.org/downloads) ou [Firefox](https://github.com/mozilla/geckodriver/releases).
    - Certifique-se de que a versão do Webdriver é compatível com a do seu navegador!
    - Caso tenha problema com algum navegador, tente com outro.
    - **Indico a utilização do Firefox, pois o Chrome apresenta alguns problemas de compatibilidade com o modo 'Comment'.**
  - Mova o Webdriver (apenas o driver e não a pasta!) para:
   ```sh
sudo mv ~/local_do_driver/driver /usr/local/bin

ou

sudo mv ~/local_do_driver/driver /usr/bin

```