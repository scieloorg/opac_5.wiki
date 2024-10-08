Update: Development team, 18-Ago-2024

### Introdução
Este guia instrui como gerar os arquivos com os termos traduzíveis e como completá-los com as traduções


### Preparação

Obter uma cópia do projeto do github, executando o seguinte comando: 

```console
git clone git@github.com:scieloorg/opac_5.git
```


### Como criar os arquivos com os termos traduzíveis

Executar o seguinte comando: 

```console
export LANG=pt && make create_catalog

```

O resultado desse comando é a criação de um novo arquivo na pasta _translations_: 

![Screenshot 2024-08-05 at 16 38 50](https://github.com/user-attachments/assets/c882c03a-2297-4b81-aa3b-24549380c0f3)


### Como atualizar os arquivos com os termos traduzíveis

Executar o seguinte comando: 

```console
make update_catalog
```

O resultado deste comando é a criação ou atualização dos arquivos .po

![Screenshot 2024-08-05 at 16 40 40](https://github.com/user-attachments/assets/e632dbc1-aeae-4049-b72b-be5b0983be24)


### Os arquivos .po (arquivos de tradução)

Estes arquivos seguem o seguinte padrão: 


#### Cabeçalho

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
```


#### Corpo

Segue uma sequência de termos original (msgid) e tradução (msgstr)

```

#: actionlog/templates/object_action_list.html:7 txpermissions/forms.py:18
msgid "User"
msgstr ""

#: actionlog/templates/object_action_list.html:8
msgid "Action"
msgstr ""

```

### Como otimizar os arquivos com os termos traduzidos

Executar o seguinte comando: 

```console
make compile_messages
```

compila as traduções dos .po em arquivos .mo prontos para serem utilizados


Resultado desse comando: 

![Screenshot 2024-08-05 at 16 44 32](https://github.com/user-attachments/assets/5c8f4df0-9117-4fb9-8ef4-2d2e5fb7da81)


### Como completar com as traduções

Os arquivos a serem editados são messages.po. É possível editar os arquivos de tradução em qualquer editor de texto.

Eles estão em https://github.com/scieloorg/opac_5/tree/master/opac/webapp/translations, nas pastas com os respectivos idiomas ("en", "es", "es_MX", "es_ES", "pt_BR").


As linhas `msgstr ""` devem ser completadas com a respectiva tradução.
Por exemplo:

**Antes**

```

#: actionlog/templates/object_action_list.html:7 txpermissions/forms.py:18
msgid "User"
msgstr ""

#: actionlog/templates/object_action_list.html:8
msgid "Action"
msgstr ""

```

**Depois**

```

#: actionlog/templates/object_action_list.html:7 txpermissions/forms.py:18
msgid "User"
msgstr "Usuário"

#: actionlog/templates/object_action_list.html:8
msgid "Action"
msgstr "Ação"

```


### Como atualizar as traduções no projeto


Após finalizado a tradução, abrir um solicitação de incorporação ("Pull Request") dessa alteração no projeto. 


### Como adicionar um novo idioma na interface

Após realizado todos os procedimentos de criação dos arquivos de tradução e possível habilitar um novo idioma na interface adicionando no arquivo de variável de ambiente _.flask_ uma nova entrada, veja: 

Definição padrão do arquivo .flask para a variável OPAC_LANGUAGES

```shell
OPAC_LANGUAGES="{'pt_BR': 'Português','en': 'English','es': 'Español'}"
```

Para adicionar um novo idioma que previamente contenha suas traduções é necessário alterar essa variável, suponhamos que iremos adiciona o idioma Italiano, veja:

```shell
OPAC_LANGUAGES="{'pt_BR': 'Português','en': 'English','es': 'Español', 'it' 'Italian'}"
```


### Como contribuir sem uso de git


Esse procedimento é mais recomendado para quem deseja somente realizar a tradução e os procedimentos de incorporação é de responsabilidade da equipe de desenvolvimento do SciELO.

Acessar a pasta https://github.com/scieloorg/opac_5/tree/master/opac/webapp/translations através do github e copiar arquivo .po, veja na imagem como baixar esse arquivo: 

![Screenshot 2024-08-16 at 07 32 10](https://github.com/user-attachments/assets/77c854f6-7ed2-4281-9e81-29cb4d3be8b6)

Se os arquivos não existirem, enviar um e-mail solicitando os arquivos de um novo idioma. 

Para editar o arquivo diretamente no github é necessário ter uma conta no github, veja o link com instruções para criar uma conta: https://docs.github.com/pt/get-started/start-your-journey/creating-an-account-on-github

É possível editar o arquivo clicando no link de edição assim como mostra a imagem: 

<img width="1797" alt="Screenshot 2024-08-19 at 07 28 07" src="https://github.com/user-attachments/assets/9d550398-a5c3-4790-83d9-0abc31a31906">

Realizar a tradução do arquivo .po 

Após a concluído a tradução enviar um e-mail solicitando a incorporação da tradução.



