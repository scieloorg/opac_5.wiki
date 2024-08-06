Update: Development team, 05-Ago-2024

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


Criando um _catalog_ de um novo idioma: 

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

