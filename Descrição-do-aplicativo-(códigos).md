# Main
<img width="642" height="694" alt="image" src="https://github.com/user-attachments/assets/537613c1-4958-460b-ad0f-c8122e6cb891" /><br>

- Esse código carrega um arquivo JSON com dados de filmes, imprime cada filme no console e depois inicia um aplicativo Flutter exibindo a tela Paginal como página inicial.

# Classe filmes <br>
![image](https://github.com/user-attachments/assets/a9ee263c-bd9b-4855-acee-06710f3618fe)<br>

- Classe filmes, feita para armazenar as informações da lista filme, para abrir as imagens dos filmes que estarão sendo apresentadas na tela. (foi apagada por não ter mais funcionalidade, já que a lista acabou sendo substituida pelo json no console)


# Classe filme <br>

<img width="765" height="692" alt="image" src="https://github.com/user-attachments/assets/ca2553b2-0de3-4735-897e-4f460b123d71" /><br>
<img width="835" height="506" alt="image" src="https://github.com/user-attachments/assets/e2ccef8f-2749-473d-a15b-d8d49f6101c2" /><br>


- Classe filme, feita para armazenar as informações da lista filme, para apresentar os textos na tela (com nome, sinopse, imagem não clicavel, genero, sinopse, dado de lançamento, direção, elenco, empresa produtora do filme e link do filme). 

# Classe elenco <br>

<img width="456" height="222" alt="image" src="https://github.com/user-attachments/assets/ebd5a1d3-6e94-4b7d-a0cd-2f8f70739fac" /><br>

- Classe elenco, feita para armazenar as informações do elenco do filme, composto por ator e personagem, que será apresentada em forma de texto na tela. 

# Classe Pagina1 <br>

<img width="1211" height="622" alt="image" src="https://github.com/user-attachments/assets/4100106a-7550-4eb4-9f72-bc53b69cf4fe" /><br>
<img width="1076" height="397" alt="image" src="https://github.com/user-attachments/assets/ba60a6be-3db9-46b4-a878-5acc0621caad" /><br>
<img width="759" height="469" alt="image" src="https://github.com/user-attachments/assets/06f5f7de-8877-4f70-8678-e4edc5f11dfa" /><br>
<img width="923" height="636" alt="image" src="https://github.com/user-attachments/assets/cd0e0517-e7c1-40ee-a4b3-0258b9794bc1" />




- Classe pagina1, feita para armazenar widgets e ações presentes na tela inicial (posters, botões de direcionamento de página e nomes dos filmes).

## Criando o widget, appBar e editando background <br>

![image](https://github.com/user-attachments/assets/95209113-1a37-49e3-8836-a12fc92eb843)

- O widget está sendo criado a partir do comando widgetbuild. Em seguida foi mudado a cor do background para um tom escuro, semelhante ao preto(para combinar com o protótipo e a segunda tela) e criada uma appBar para a organização e nomear a tela ("Início"), com seu background sendo mudado para roxo acizentado.

## Body <br>

<img width="916" height="538" alt="image" src="https://github.com/user-attachments/assets/96292697-26d9-4505-b004-070e769ae738" />
<img width="798" height="449" alt="image" src="https://github.com/user-attachments/assets/ed4d6b56-118b-47a9-8487-cbd6ef7ffa92" />



- No body estão sendo colocadas as informações do widget, que é composto por uma imagem do filme e um botão que ao ser clicado direcionará o usuário para a tela 2. Além disso, agora as imagens estão listadas por números, de forma que ao clicar na imagem 1, por exemplo, o usuário irá ser direcionado á tela com o mesmo número correspondente, corrigindo o erro de todos os botões irem para a mesma tela.

## Botões <br>

<img width="947" height="630" alt="image" src="https://github.com/user-attachments/assets/012d372d-7f16-465a-8540-7acbe0652c72" />

- Configurando botões dos filmes e suas propriedades.




# Classe pagina2 <br>

<img width="702" height="231" alt="image" src="https://github.com/user-attachments/assets/5e1fec34-1fe3-4913-b6bd-d749d595ceba" />


- Classe que representa a tela de filmes, nela estará contido o carrossel de imagens do filme, lista das classes filmes, filme e elenco e um botão para retorno á tela inicial.

## Controller do carrossel <br>

![image](https://github.com/user-attachments/assets/98ddc4b3-6e96-4281-aa3c-32eed4d3d4e4)

- Controlador de página que irá permitir que o carrossel seja acionado a partir da instância 'pagectrl' 

## Lista de Filmes <br>

<img width="1250" height="434" alt="image" src="https://github.com/user-attachments/assets/5739584c-69f2-46f2-94fb-f83f05d01c94" />
<img width="1331" height="364" alt="image" src="https://github.com/user-attachments/assets/1412a73e-208f-48be-8b50-4d9bc6b4b7cb" />
<img width="1197" height="344" alt="image" src="https://github.com/user-attachments/assets/b77331b1-6208-478c-a3c1-6bd6c8788584" />
<img width="1228" height="368" alt="image" src="https://github.com/user-attachments/assets/9624a83f-b3fe-4ec2-8663-cba1c7358c59" />
<img width="1485" height="384" alt="image" src="https://github.com/user-attachments/assets/16d192f7-78be-4a7c-828b-df4ac690f7e3" />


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

## Botões de atalho para redes sociais e youtube

<img width="586" height="592" alt="image" src="https://github.com/user-attachments/assets/292d891c-1741-4551-9a3e-a421888f1ae4" />

- Botões que usam das funções "abrelink" e "abreRedes' para detectar o link dos respectivos filmes e direcionar o usuário de acordo com os caminhos dados.

# JSON
<img width="1872" height="816" alt="Json" src="https://github.com/user-attachments/assets/73237038-e2a8-4708-8214-3ad286146fd0" />

- É uma listagem de todos os filmes, guardando titulo, descrição, imagem, gênero e ano de lançamento.