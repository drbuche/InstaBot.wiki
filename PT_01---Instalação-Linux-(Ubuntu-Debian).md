# Tutorial de Instalação Linux

### Requisitos
- Python 3 with pip
- Scrapy
- Selenium
- Seu webdriver favorito (firefox é altamente recomendado)
- Linux (baseado em ubuntu/debian)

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
```sh
# Atenção: se você tiver python 2 instalado, talvez você precise utilize o pip3 ao invés do pip.
# Atualizando o pip para versão mais recente (opcional)
pip install --upgrade pip

# Instalando selenium
pip install selenium

# Instalando scrapy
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