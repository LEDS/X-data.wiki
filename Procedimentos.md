Essa seção apresenta os procedimentos para instalar e utilizar o X-Data.

## **Procedimentos Iniciais**:

* Instalar o Python 3.5.
* Instalar o Postqresql.
* Criar o banco de dados com o nome de Xdata.
* Instalar e criar o ambiente do python com VirtualEnv.
* Clonar o git do X-Data.
* Instalar o Django por meio do pip e com os requisitos definidos no requeriments.txt
* Alterar o usuário e senha do banco no arquivo settings.py

## **Procedimentos para crias as tabelas**:
* Executar o comando **source /env/bin/activate** para carregar o VirtualEnv.
* Entrar na pasta Xdata 
* Executar o comando **python manage.py migrate**

## **Procedimento para carregar os dados no banco criado**:

* Entrar na pasta sql. 
* Copiar o arquivo db.json para a pasta xdata
* Executar o comando: **python manage.py loaddata db.json**

That's all Folks!
 
