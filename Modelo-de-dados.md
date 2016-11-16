A imagem abaixo apresenta o diagrama de classes que foi mapeado para o banco de dados.

![](https://github.com/LEDS/X-data/blob/master/Modelos/ModeloClasses.png)

Descrição das entidades:

* **Instituição**: representa um Instituto Federal de Tecnologia e Educação (IF). Ex. IFES
* **Campus**: representa um campus do IF como, por exemplo, Campus Serra. 
* **Departamento**: representa um departamento ou coordenadoria de um IF como, por exemplo, a Coordenadoria de Informática e Coordenadoria de Automação Industrial.
* **Curso**: representa um curso ofertado pela Coordenadoria como, por exemplo, o curso técnico de informática.
* **Situação**: representa as possíveis situações que um aluno pode assumir ao entrar no IF. As situações estão de acordo com os termos definidos pelo **[Manual para cálculo dos indicadores de gestão das Instituições da Rede Federal de Educação Profissional, Científica e Tecnológica – 2.0](http://sitesistec.mec.gov.br/images/arquivos/pdf/manual_de_indicadores_da_rfepct_2016.pdf)**::
     + **Matriculado**:
     + **Cancelado**:
     + **Transferido para o Exterior**:
     + **Evasão**:
* Período: representa o período que um curso foi ofertado à comunidade.
* Pessoa: representa um cidadão que se tornou aluno do IF.
* Cor: representa a cor de uma pessoa. Os valores foram retirados do [Sistema Classificatório de "Cor ou Raça" do IBGE](http://www.ipea.gov.br/portal/images/stories/PDFs/TDs/td_0996.pdf).
* Sexo:representa o sexo de uma pessoa.
* Endereço: representa o endereço que uma pessoa. Ao longo da vida de um aluno, esse pode ter um ou mais endereços.
* Município: representa um município do estado.
* Estado: representa o estado da federação. 
* Aluno: representa um aluno do IF. Uma pessoa apenas se torna aluno quando uma pessoa realiza a matricula em um curso.

