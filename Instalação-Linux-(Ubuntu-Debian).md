# Tutorial de Instalação Linux

### Requisitos
- python 3 with pip
- scrapy
- selenium
- seu webdriver favorito (firefox é altamente recomendado)
- linux (baseado em ubuntu/debian)

### Inicialização
```sh
# baixar repositório
git clone https://github.com/drbuche/InstaBot.git

# acessar a pasta clonada
cd InstaBot

# atribuir permissões
chmod +x scrapy_twitter.py
chmod +x main_bot.py
```

### Instalar Requisitos
```sh
# atenção: se você tiver python 2 instalado, talvez você precise utilize o pip3 ao invés do pip.
# atualizando o pip para versão mais recente (opcional)
pip install --upgrade pip

# instalando selenium
pip install selenium

# instalando scrapy
pip install scrapy
```

---

### Instalação WebDriver

#### Firefox (recomendado)
```sh
# baixar firefox webdriver
wget https://github.com/mozilla/geckodriver/releases/download/v0.27.0/geckodriver-v0.27.0-linux64.tar.gz

# descomprimir o arquivo
tar -xvf geckodriver-v0.27.0-linux64.tar.gz

# mover o arquivo para pasta bin
sudo mv geckodriver /usr/local/bin
```
#### Chrome
```sh
# baixar chromedriver
wget https://chromedriver.storage.googleapis.com/86.0.4240.22/chromedriver_linux64.zip

# descomprimir o arquivo
unzip chromedriver_linux64.zip

# mover o arquivo para pasta bin
sudo mv chromedriver /usr/local/bin
```