# Tutorial de Instalação no Mac OSX

### Requisitos
- Python 3 com pip
- Scrapy
- Selenium
- Seu webdriver favorito (Recomendo usar Firefox)
- Mac OSX

### Inicialização
```sh
# Baixar repositório
git clone https://github.com/drbuche/InstaBot.git

# Acessar a pasta clonada
cd InstaBot

# Atribuir permissões
chmod +x scrapy_twitter.py
chmod +x main_bot.py
```

### Instalar Requisitos
**Nota, caso não tenha Python3 instalado, você pode utilizar o [Homebrew](https://brew.sh).**

```sh
# install python3 (caso não tenha)
brew install python@3.8

# Atenção: se você tiver python 2 instalado, talvez você precise utilize o pip3 ao invés do pip.
# Atualizando o pip para versão mais recente
pip install --upgrade pip

# instalando selenium
pip install selenium

# instalando scrapy
pip install scrapy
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

### Instalação WebDriver - Para versões menos recente do navegador.

- Baixe o Webdriver referente ao navegador: [Chrome](https://chromedriver.chromium.org/downloads) ou [Firefox](https://github.com/mozilla/geckodriver/releases).
    - Certifique-se de que a versão do Webdriver é compatível com a do seu navegador!
    - Caso tenha problema com algum navegador, tente com outro.
    - **Indico a utilização do Firefox, pois o Chrome apresenta alguns problemas de compatibilidade com o modo 'Comment'.**
    - Mova o Webdriver (apenas o driver e não a pasta!) para a pasta que contém o modulo [main_bot.py](https://github.com/drbuche/InstaBot/blob/master/instabot/main_bot.py).