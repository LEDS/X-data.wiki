Essa seção apresenta os procedimentos para instalar e utilizar o X-Data.

## Procedimentos Iniciais:

* Instalar o Python 3.5.
* Instalar o Postqresql.
* Criar o banco de dados xdata com o script db.sql, presente na pasta sql.
* Instalar e criar o ambiente do python com VirtualEnv.
* Clonar o git do X-Data.
* Instalar o Django por meio do pip e com os requisitos definidos no requeriments.txt

## Procedimento para carregar os dados no banco criado:

* Copiar o arquivo xdata.dump para a pasta xdata
* executar o comando: python manage.py loaddata xdata.dump
* That's all Folks!
 
