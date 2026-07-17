## Como executar o código?
* Para executar o código, recomendo a criação de um env local(.env). Pra isso, siga os seguintes passos(caso esteja no Linux):
````bash
# Dentro da raíz do projeto:

# Criação do .env
python -m venv .env

# Ativacao da env local
source .env/bin/activate
# Essa parte é a que mais varia de acordo com o seu SO. 
# Verifique como é o comando de ativação caso você esteja no Windows ou MacOS

# instala as libs do projeto no env local
pip install -r requirements.txt
````

Após esse passo a passo, você pode executar o comando a  no terminal(desde que esteja na raiz deste projeto):
````
python main.py
````

Ou ir pelo caminho mais interessante: `Visualizar o Notebook`

- Para isso, abra seu terminal e dê os seguintes comandos:

````bash
jupyter lab
````
* Esse comando abrirá um servidor local na raiz deste projeto e abrirá uma página com uma interface no seu navegador. Lá você deve ir até `Lista_05_IA.ipynb` e dar dois cliques para abrir o notebook. Após isso, comece a clicar no [botão de play] na aba abaixo do "indicador de pagina" do Lista_05_IA.ipynb. Ele executará cada celula e assim você conseguirá acompanhar o processo sem mais problemas.

- Para finalizar o servidor local, no seu terminal:

````bash
# Aperte ctrl+C

# Vai aparecer isso:
1 active kernel
    Jupyter Server 2.20.0 is running at:
    http://localhost:8888/lab?token=<token>
        http://127.0.0.1:8888/lab?token=<token>
Shut down this Jupyter server (y/[n])?

# Digite y no terminal e dê enter. Ou só mata o terminal mesmo que da certo.
````

Ou simplesmente visualize o `Lista_05_IA.ipynb`, mas você não conseguirá executar o código caso queira testar mudar o valor de alguma variavel ou parametro.

