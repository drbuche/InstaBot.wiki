# Utilizando!
- 1 – Em [__main__.py](https://github.com/drbuche/InstaBot/blob/master/instabot/__main__.py) coloque as referências na lista (*você pode abri-lo com qualquer Notepad ou utilizando uma IDE*) .
    - Caso a busca seja feita for hashtags, coloque as hashtags que deseja realizar a busca dentro da lista `hashtags` ou, caso opte por Trending Hashtags,  certifique-se de ter realizado o scraping (passo 2.5).
    - Caso prefira realizar o processo em seguidores de um perfil especifico, preencha a lista `perfis` com os perfis que deseja interagir. Isso fará com que você interaja com os 120 últimos seguidores deste perfil.
    - Caso prefira realizar o processo interagindo com fotos ligadas a um local, preencha a lista `local` com os links que deseja interagir. Isso fará com que você interaja com fotos que foram marcadas nesses locais.
       - Obs: o link deve ter o seguinte formato -> `'https://www.instagram.com/explore/locations/214448557/cuiaba-brazil/'`
 

- 2 – Coloque os comentários que deseja comentar nas respectivas listas:

	- `primeira_palavra`: Será sempre o primeiro elemento da sentença.
	- `complemento`: Pode ser o elemento logo após a 'primeira_palavra' ou ser o primeiro elemento da sentença, com um emoji logo em seguida.
	- `emoji`: Emoticon que será sempre o último elemento da sentença.
	    - **Obs: Emoticons não costumam funcionar no Chrome, apenas no Firefox.* 	
	- **Estas listas servem para criar frases aleatórias, unindo elementos distintos de forma randomica para cada comentário. Quanto mais palavras em cada grupo melhor!**

- 2.5 - Se optou por utilizar o modo 'Trending Hashtags', precisamos realizar o scraping manualmente:
    - Abra o terminal na pasta que contém o [scrapy_twitter.py](https://github.com/drbuche/InstaBot/blob/master/instabot/scrapy_twitter.py)
    - Digite o comando:
```sh
cd C: \Users\Download\InstaBot\instabot

scrapy runspider scrapy_twitter.py
```
		        	
- 3 – Abra o terminal dentro da pasta que contenha o arquivo [main_bot.py](https://github.com/drbuche/InstaBot/blob/master/instabot/main_bot.py) e use o comando:
 
- Linux:
```sh
cd ./Download/InstaBot/

python ./instabot/
# or
python3 ./instabot/
```

- Mac OSX:
```sh
cd ./Download/InstaBot/

python ./instabot/
# or
python3 ./instabot/
```

- Windows:
```sh
# O caminho deve levar até sua pasta Instabot, a mesma que contém o arquivo requirements.txt.
cd C: \Users\Download\instabot

python instabot
```

- 3.5 Caso tenha algum problema com a execução do python, altere a primeira linha do modulo [__main__.py](https://github.com/drbuche/InstaBot/blob/master/instabot/__main__.py) para:
    
 ```sh
#!/usr/bin/env python 

ou

#!/usr/bin/env python3 
```
(*você pode abri-lo com qualquer Notepad ou utilizando uma IDE*) .

- 4 – ?????
- 5 – profit!