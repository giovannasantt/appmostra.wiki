# Classe filmes <br>
![image](https://github.com/user-attachments/assets/a9ee263c-bd9b-4855-acee-06710f3618fe)<br>

- Classe filmes, feita para armazenar as informações da lista filme, para abrir as imagens dos filmes que estarão sendo apresentadas na tela. 


# Classe filme <br>

![image](https://github.com/user-attachments/assets/76382c1b-7d4e-4cdb-bf05-42d0dafffb9d)<br>

- Classe filme, feita para armazenar as informações da lista filme, para apresentar os textos na tela (com nome, sinopse, imagem não clicavel, genero, sinopse, dado de lançamento, direção, elenco, empresa produtora do filme e link do filme). 

# Classe elenco <br>

![image](https://github.com/user-attachments/assets/1239efee-beb0-414d-bf1c-8454868a482b)<br>

- Classe elenco, feita para armazenar as informações do elenco do filme, composto por ator e personagem, que será apresentada em forma de texto na tela. 

# Classe Pagina1 <br>

![image](https://github.com/user-attachments/assets/a1826b04-3e9a-4fed-b50a-926517e7eb1d)

- Classe pagina1, feita para armazenar widgets e ações presentes na tela inicial (onde ficarão os posters e futuramente lista de previes dos filmes).

## Criando o widget, appBar e editando background <br>

![image](https://github.com/user-attachments/assets/95209113-1a37-49e3-8836-a12fc92eb843)

- O widget está sendo criado a partir do comando widgetbuild. Em seguida foi mudado a cor do background para um tom escuro, semelhante ao preto(para combinar com o protótipo e a segunda tela) e criada uma appBar para a organização e nomear a tela ("Início"), com seu background sendo mudado para roxo acizentado.

## Body <br>

![image](https://github.com/user-attachments/assets/dcb1f281-dfdd-4270-8893-32d89ccafa9d)
![image](https://github.com/user-attachments/assets/51bf9ccf-9bbe-41b3-b296-c20e422c2ff5)


- No body estão sendo colocadas as informações do widget, que é composto por uma imagem do filme e um botão que ao ser clicado direcionará o usuário para a tela 2.




# Classe TelaFilmes <br>

![image](https://github.com/user-attachments/assets/5324c702-4e52-4bd3-9cdc-3b7c83616f8f)

- Classe que representa a tela de filmes, nela estará contido o carrossel de imagens do filme, lista das classes filmes, filme e elenco e um botão para retorno á tela inicial.

## Controller do carrossel <br>

![image](https://github.com/user-attachments/assets/98ddc4b3-6e96-4281-aa3c-32eed4d3d4e4)

- Controlador de página que irá permitir que o carrossel seja acionado a partir da instância 'pagectrl' 

## Lista de Filmes <br>

![image](https://github.com/user-attachments/assets/41658cc7-f4a7-480e-b869-c06de1c0726f)

- Lista herdada das classes Filme e Elenco, nela estarão as informações principais dos filmes apresentados.

## initState e dispose <br>

![image](https://github.com/user-attachments/assets/fc7ebc7f-be65-4036-a9b9-0383e0d13dcf)

- Para que uma ação seja iniciada e posteriormente interrompida, assim sendo possível repeti-la diversas vezes.

## Body, appBar, Carrossel

![image](https://github.com/user-attachments/assets/46a506e1-2fe0-4107-8bb0-6b74abdf1f9a)
![image](https://github.com/user-attachments/assets/f11be4b7-887f-4ddf-b0d9-b0445f108fbf)
![image](https://github.com/user-attachments/assets/5ab5f167-961d-477c-afd0-3fa7f6e74ecb)

- No body foram colocados os widgets e ações presentes na tela, nele foram feitas alterações na cor do background (para preto). Em seguida, foi adicionada uma appBar para organização visual do app, contendo nome da tela ("Filmes"), mudança na cor da fonte do texto, mudança no background para um tom de roxo acizentado (semelhante ao protótipo) e adicionado um ícone de menu hamburguer (puramente por estética) .O carrossel será utilizado para estabelecer um fluxo de imagens (posters dos filmes) e textos (lista Filmes), com dois botões de avançar para o próximo filme e voltar ao anterior, além de ter um botão para voltar á tela inicial (página1).

## Botões do carrossel (anterior e próximo) <br>

![image](https://github.com/user-attachments/assets/3e65c9d8-c16f-404d-948b-918fdf51a85a)

- Botões com funcionalidade para avançar e voltar dentro do carrossel de filmes.

## Botão para tela de inicio <br>

![image](https://github.com/user-attachments/assets/8f941ee8-e149-4ca4-afb7-b006fec5c5dc)

- Botão com funcionalidade para voltar á tela inicial (pagina1).


