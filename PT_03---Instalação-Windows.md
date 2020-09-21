# Tutorial de Instalação Windows

### Requisitos
- Python 3 com pip
- Scrapy
- Selenium
- Seu Webdriver favorito (Recomendo usar Firefox)
- Windows 


### Inicialização
```sh
# Baixar repositório
git clone https://github.com/drbuche/InstaBot.git

# Acessar a pasta clonada
cd InstaBot

```

### Instalar Requisitos
- Baixe o [Python](https://www.python.org/downloads/) e instale (lembre-se de marcar a opção Path).

```sh
# Atualizando o pip para versão mais recente (opcional)
pip install --upgrade pip
-m pip install --upgrade pip

# Instalando Selenium
pip install selenium

# Instalando scrapy
pip install scrapy
```
   

- Caso tenha problemas na instalação do Scrapy, você deve baixar o [Anaconda](https://www.anaconda.com/products/individual).
    - Após instalar, abra o Anaconda Prompt (anaconda3) e digite o comando:

```sh
conda install scrapy

# Caso preferir, você pode instalar o selenium dentro do Anaconda, após isso você pode realizar todos os comandos do InstaBot dentro deste prompt.

conda install selenium
conda install Scrapy

```   
- Todos os procedimentos referente aos comandos `Scrapy` do tópidco [Utilizando!](#utilizando) , devem ser realizados dentro deste prompt.   

### Instalação WebDriver

- Baixe o Webdriver referente ao navegador: [Chrome](https://chromedriver.chromium.org/downloads) ou [Firefox](https://github.com/mozilla/geckodriver/releases).
    - Certifique-se de que a versão do Webdriver é compatível com a do seu navegador!
    - Caso tenha problema com algum navegador, tente com outro.
    - **Indico a utilização do Firefox, pois o Chrome apresenta alguns problemas de compatibilidade com o modo 'Comment'.**
    - Mova o Webdriver (apenas o driver e não a pasta!) para a pasta que contém o modulo [main_bot.py](https://github.com/drbuche/InstaBot/blob/master/instabot/main_bot.py).