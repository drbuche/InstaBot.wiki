# Tutorial de Instalação Windows

### Requisitos
- Python 3 com pip
- Scrapy
- Selenium
- Seu Webdriver favorito (Recomendo usar Firefox)
- Windows 


### Inicialização
```sh
# Clone o repositório com o comando abaixo ou baixe diretamente clicando no botão verde escrito "CODE".
git clone https://github.com/drbuche/InstaBot.git

# Acessar a pasta clonada
cd C: \Users\Download\instabot

```

### Instalar Requisitos
- Baixe o [Python](https://www.python.org/downloads/) e instale (lembre-se de marcar a opção Path).
- Você deve baixar o [Anaconda](https://www.anaconda.com/products/individual).
    - Após instalar, abra o Anaconda Prompt (anaconda3) e digite o comando:

```sh
# Você pode usar esse comando para instalar todas as dependências automaticamente
# Dependendo das versões do Python em seu computador, o comando pip pode variar entre pip e pip3, deixei as 2 opções abaixo.
# Abra o terminal dentro da pasta Instabot, que contem o arquivo 'requirements.txt' e digite o comando: 

cd C: \Users\Download\instabot

# upgrade pip 
pip install --upgrade pip
-m pip install --upgrade pip

pip3 install --upgrade pip
-m pip3 install --upgrade pip

# install requirements
conda install --file requirements.txt

# Se o comando conda não funcionar, tente:
pip install -r requirements.txt
pip3 install -r requirements.txt


```
- Caso tenha algum problema com a instalação automática, faça a instalação manual.

```sh
# Atenção: caso ainda tenha problema, troque o termo conda por pip ou pip3

pip3 install --upgrade pip
pip install --upgrade pip

conda install scrapy
conda install selenium
conda install Scrapy
conda install python-i18n
conda install PyYAML
```
- Todos os procedimentos referentes aos comandos do tópidco [Utilizando!](#utilizando) , devem ser realizados dentro deste prompt. 
- Você sempre deve utilizar o Bot com Anaconda Prompt.  


### Sem Anaconda (Não recomendado)

```sh
# Atualizando o pip para versão mais recente
pip install --upgrade pip
-m pip install --upgrade pip

pip3 install --upgrade pip
-m pip3 install --upgrade pip
```
- Dependências

```sh
# Você pode usar esse comando para instalar todas as dependências automaticamente
# Abra o terminal dentro da pasta Instabot, que contem o arquivo 'requirements.txt' e digite o comando: 

pip install -r requirements.txt

pip3 install -r requirements.txt


```
- Caso tenha algum problema com a instalação automática, faça a instalação manual.

```sh
# Atenção: se você tiver python 2 instalado, talvez você precise utilize o pip3 ao invés do pip.

# Instalando selenium
pip install selenium
pip3 install selenium

# Instalando scrapy
pip install scrapy
pip3 install scrapy

# Instalando PyYAML
pip install PyYAML
pip3 install PyYAML

# Instalando i18n
pip install python-i18n
pip3 install python-i18n
```

   


### Instalação WebDriver

- Baixe o Webdriver referente ao navegador: [Chrome](https://chromedriver.chromium.org/downloads) ou [Firefox](https://github.com/mozilla/geckodriver/releases).
    - Certifique-se de que a versão do Webdriver é compatível com a do seu navegador!
    - Caso tenha problema com algum navegador, tente com outro.
    - **Indico a utilização do Firefox, pois o Chrome apresenta alguns problemas de compatibilidade com o modo 'Comment'.**
    - Mova o Webdriver (apenas o driver e não a pasta!) para a pasta do Instabot, que contém o arquivo requirements.txt.