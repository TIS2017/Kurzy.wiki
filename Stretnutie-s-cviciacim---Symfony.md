VYTVORENIE PROJEKTU >>  symfony new nazov 3.4
SPUSTENIE SERVERU NA LOCALHOSTE >> bin/console server:start 0.0.0.0:8000

v phpMyAdmin vyrobim noveho usera (users accounts...najlepsie meno a heslo rovnake)
app-config-parameters.yml  (tam vlozime jeho meno, user, heslo)

ideme vytvarat novu entitu post
do konzoly:
bin/console generate:doctrine:entity
shortcutname: AppBundle:Post
configuration format: nic-enter
fileds: title
type: string
is nullable: enter
unique: enter

ked nechceme dalsie, dame enter
vytvorila sa nam entita

bin/console doctrine:schema:create - vytvori tabulku v databaze
bin/console doctrine:generate:crud - vytvori controllery pre CREATE, DELETE...
	meno entity: AppBundle:Post
	odklikame enter

zase dame creatnut schemu(?? asi)
vyhodime dafault controller
v tomto nasom novom controleri  len 
/**
*Post controller
**/ nic viac, ziadne route ani nic

{% nieco vykonaj %}
{{ nieco zobraz }}
datum|date{{YYYY-MM-DD}}  datum preformatuje podla zadaneho (cez pipe)

flash message - jednorazova sprava/chybova hlaska

@Assert|NotNull()
@Assert|NotBlank()
---pridame ich do entity ku konkretnemu fieldu do anotacii
---tieto kontroluju ci je zadane pole ked odosielame formular, inak to nevlozi do db
---(este nieco treba importovat aby to slo - vygooglime :) )


pre vlozenie entit co spravil Michal:
treba to vlozit do src/AppBundle/Entity, 
dat tomu spravny namespace a repository

na git potom pushujeme cely projekt