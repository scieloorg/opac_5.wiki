Update: Development team, 05-Ago-2024

### Como contribuir com a tradução do Site SciELO

Para contribuir é necessário que os arquivos de tradução sejam atualizados com novos termos traduzidos, para isso é necessário que seja baixado os arquivos contidos na pasta: https://github.com/scieloorg/opac_5/tree/master/opac/webapp/translations

Dentro dessa pasta é possível obter os arquivos de tradução atualmente dos seguintes idiomas: ["en", "es", "es_MX", "es_ES", "pt_BR"]

É possível editar os arquivos de tradução em qualquer editor de texto.

### Opcões para o processo de tradução

#### Realizar a cópia dos arquivos de tradução através da cópia do projeto no github 

_Nesse caso é necessário está com infraestrutura do git instalado na máquina e com um conhecimento prévio sobre git._

> Esse procedimento é mais recomendado para desenvolvedores

Realizar o clone do projeto no github 

`git clone git@github.com:scieloorg/opac_5.git`

Acessar a pasta **<PROJETO>/opac/webapp/translations**

Eleger uma tradução existe ou criar uma nova(veja logo a baixo como definir um novo idioma no projeto, na seção: _Criando um _catalogo_ de um novo idioma_)

Para entender mais sobre o formato dos arquivos de tradução e como traduzir veja a seção: _Sobre os arquivos .po(arquivos de tradução)_

Após finalizado a tradução abrir um solicitação de incorporação dessa alteração no projeto "Pull Request"(PR).  

#### Tradução dos arquivos de tradução e envio para equipe do SciELO

Esse procedimento é mais recomendado para quem deseja somente realizar a tradução e os procedimentos de incorporação é de responsabilidade da equipe de desenvolvimento do SciELO.

Acessar a pasta https://github.com/scieloorg/opac_5/tree/master/opac/webapp/translations através do github e copiar arquivo .po, veja na imagem como baixar esse arquivo: 

![Screenshot 2024-08-16 at 07 32 10](https://github.com/user-attachments/assets/77c854f6-7ed2-4281-9e81-29cb4d3be8b6)

Para editar o arquivo diretamente no github é necessário ter uma conta no github, veja o link com instruções para criar uma conta: https://docs.github.com/pt/get-started/start-your-journey/creating-an-account-on-github

É possível editar o arquivo clicando no link de edição assim como mostra a imagem: 

<img width="1797" alt="Screenshot 2024-08-19 at 07 28 07" src="https://github.com/user-attachments/assets/9d550398-a5c3-4790-83d9-0abc31a31906">


Realiza a tradução do arquivo .po 

Para entender mais sobre o formato dos arquivos de tradução e como traduzir veja a seção: _Sobre os arquivos .po(arquivos de tradução)_

Após a concluído a tradução enviar um e-mail solicitando a incorporação da tradução ou de um novo idioma, para criar um novo idioma veja a seção: _Criando um _catalog_ de um novo idioma_) 


### Sobre os arquivos .po(arquivos de tradução)

Para realizar a internacionalização do _site_ é necessária a criação de um conjunto de arquivos que serão responsáveis pelo armazenamento das traduções. 

Esses arquivos apresentam a extensão .po e devem atendem ao seguinte padrão: 

```
# FIRST AUTHOR <email@address>, YEAR.
#
msgid ""
msgstr ""
"Project-Id-Version: Transifex\n"
"Report-Msgid-Bugs-To: \n"
"POT-Creation-Date: 2018-03-29 12:41+0000\n"
"PO-Revision-Date: 2018-03-29 12:43+0000\n"
"Last-Translator: Transifex\n"
"Language-Team: English (https://app.transifex.com/transifex/transifex/language/en/)\n"
"MIME-Version: 1.0\n"
"Content-Type: text/plain; charset=UTF-8\n"
"Content-Transfer-Encoding: 8bit\n"
"Language: en\n"
"Plural-Forms: nplurals=2; plural=(n != 1);\n"


#: actionlog/templates/object_action_list.html:7 txpermissions/forms.py:18
msgid "User"
msgstr ""

#: actionlog/templates/object_action_list.html:8
msgid "Action"
msgstr ""
```

Repare que é colocado uma _msgid_ que é o **id** da tradução e o _msgstr_ é o valor traduzido.

Na prática, a criação de novas traduções é possível a partir da execução dos seguinte comandos: 


Criando um _catalogo_ de um novo idioma: 

```
make create_catalog    

```             

cria o catálogo para o idioma definido pela variável LANG, a partir das strings: opac/webapp/translations/messages.pot executar: $LANG=en make create_catalog

Com a variável de ambiente é possível rodar o seguinte comando: 

```
export LANG=pt && make create_catalog

```

O resultado desse comando é a criação de um novo arquivo na pasta _translations_: 


![Screenshot 2024-08-05 at 16 38 50](https://github.com/user-attachments/assets/c882c03a-2297-4b81-aa3b-24549380c0f3)


Após a criação de um novo catálogo, é possível executar os comandos de atualização das traduções: 

```
make update_catalog
```

Com esse comando os arquivos .po são atualizados com novos _msgid_ e _msgstr_

Resultado desse comando: 

![Screenshot 2024-08-05 at 16 40 40](https://github.com/user-attachments/assets/e632dbc1-aeae-4049-b72b-be5b0983be24)


Para otimização da leitura desses arquivos pela aplicação existe o conceito de compilar as mensagens.

Comando para ser executado pós tradução das mensagens: 

```
make compile_messages
```

compila as traduções dos .po em arquivos .mo prontos para serem utilizados

Resultado desse comando: 



![Screenshot 2024-08-05 at 16 44 32](https://github.com/user-attachments/assets/5c8f4df0-9117-4fb9-8ef4-2d2e5fb7da81)

