[[Catégorie:Applicatifs]]
{{introduction | Cette page va vous permettre de mettre en place l'application GDL, utilisant php5, composer, une base de donné PostgreSql, Symfony et un serveur apache. }}
==configuration matérielle==
J'utilise un système d'exploitation Ubuntu 14.4.

==Prérequis==
Il va falloir installer différent logiciel pour le bon fonctionnement du site GDL. Les logiciels obligatoires: apache2, PostgreSql, git, php5 et c'est librairie
<br>
Donc pour l'installation :
{{Console root | apt-get install apache2 apt-get install apache2 postgresql git php5 php5-curl php5-intl git php5 php5-curl php5-intl php-apc}}<br />

==installation==
===Composant===
Pour l'installation, nous allons avoir besoin d'installer php5-ldap pour notre connexion à ldap grâce à php.

{{Console root | apt-get install php5-ldap}}
il faut installer le package pour la connexion à postgres:
{{Console root | apt-get install php5-pgsql}}
<br />
{{ Avertissement | le serveur doit avoir un accès https et http}} 
si vous êtes sous debian faire les 2 lignes ici avant:
{{Console root | apt-get install curl}}<br />
{{Console root | <nowiki>curl -sL https://deb.nodesource.com/setup | bash -</nowiki> }}
Installation de nodejs pour notre compilateur:
{{Console root | apt-get install nodejs}}
{{note | Faire attention que le fichier node doit être dans /usr/bin/nodejs et la librairie /usr/lib/node_modules }}



il va falloir maintenant installer un compilateur LESS pour le css. 

{{Console root | apt-get install npm}}

Ensuite installation de du compilateur : 

{{Console root | npm install less -g}}<br />

===Installation de l’application===
Il faut se placer dans le dossier ou l’on souhaite installer l’application:
{{Console | cd /var/www}}
Cloner le répertoire git sur le serveur:
{{Console root | git clone https://github.com/AdrienHuygens/GestionLog.git gdl}}
on se place dans le dossier gdl:
{{Console | cd gdl}}
Installation de composer:
{{Console root | php curl -sS https://getcomposer.org/installer &#124; php}}
{{note | Pour Debian :}}
{{Console root |  curl -sS https://getcomposer.org/installer &#124; php}}
Mise en place des sources et mise à jour.
{{Console root | php composer.phar update}}
 [[Fichier:GdlConsole.png |center]]

{{note | Si après l'installation une erreur survient comme quoi il n’a pas réussi à vider les caches ce n'est pas grave on corrige le problème par la suite.}}<br />

===Configuration des permissions Symfony===
Il faut commencer par vider se qui se trouve dans le dossier cache et logs et placer des droits sur c'est dossier pour que notre utilisateur www-data puisse écrire les logs et mettre en cache les informations qu'il a besoin pour le bon fonctionnement de celui-ci 
 {{Console | rm -rf app/cache/*}}
 {{Console | $ rm -rf app/logs/*}}


<br />
<br />
Il nous faut les acl sur le serveur pour les étapes qui suivent.
{{Console root| apt-get install acl}}
<br />
permet ici de donner les permissions en lecture et écriture sur le dossier logs et cache de symfony.
 {{Console | <nowiki>HTTPDUSER=`ps aux &#124; grep -E '[a]pache&#124;[h]ttpd&#124;[_]www|[w]ww-data&#124;[n]ginx' &#124; grep -v root &#124; head -1 &#124; cut -d\  -f1`</nowiki>}}<br />

 {{Console root| setfacl -R -m u:"$HTTPDUSER":rwX -m u:`whoami`:rwX app/cache app/logs}}<br />

 {{Console root | setfacl -dR -m u:"$HTTPDUSER":rwX -m u:`whoami`:rwX app/cache app/logs }}<br />


Information: http://symfony.com/fr/doc/current/book/installation.html

==Configuration==
===Apache===
Afin de pouvoir vous connecter au site en pointant sur une adresse du style http://gdl.admin.pass.be, copier et éditer le fichier {{File | /etc/apache2/sites-available/default}} en {{File | /etc/apache2/sites-available/gdl.conf}}   :

<syntaxhighlight lang="bash">
<VirtualHost *:80>
        ServerName gdl.admin.pass.be
        DocumentRoot /srv/www/gdl/
        

        <Directory /srv/www/gdl/>
                DirectoryIndex app.php
                Options Indexes ExecCGI FollowSymLinks
                AllowOverride None
                Order allow,deny
                allow from all
        </Directory>

</VirtualHost>

</syntaxhighlight>
On met le site comme disponible 
{{Console | sudo a2ensite gdl.conf}}
et il faut recharger la configuration dans apache
{{console root | /etc/init.d/apache2 reload}}
{{note | il faut un le nom DNS avant de faire cette étape }}

<br />

===Permission en écriture fichier de configuration ===
Dans la partie configuration de l'application il y a 2 fichiers ou l'application à besoin des droits en écriture dessus pour les modifier c'est le fichier parameters et parametreLdap.
{{Console | cd /var/www/gdl/app/config }}
<br>
mise en place des droits 750 sur les fichiers:
{{Console root | chmod 750 parameters.yml }}
{{Console root | chmod 750 parametreLdap.yml }}<br>

===Base de données===
Il est temps de s'attaquer à notre base de données, maintenant nous allons crée nos différentes tables. Jusqu'au moment ou on remplit notre base de données, il est préférable que le service Rsyslog soit coupé et que la base de données vide.

pour se faire :
 on stop le service Rsyslog:
{{Console root | service rsyslog stop }} 
ensuite, on vide la table systemevents crée par Rsyslog pour cela il faut se connecter à la base de données et faire un truncate
 
{{Console root|  -u postgres psql Syslog<br />
Syslog<nowiki>=</nowiki># TRUNCATE Table systemevents}}

{{ Avertissement | Pour les étapes qui suive les informations de la base de données doit être juste! on les à configurer durant le composer update }}
<br />
nous allons maintenant passée à la création des tables: certaines tables sont liées à la table systemensevent donc si elle n'est pas vide nous ne pourrons pas rajouter les champs.
{{note| il faut être dans le dossier /var/www/gdl/}}
{{Avertissement | Vous devez être le propriétaire de la table systemevents}}
{{console | php app/console doctrine:schema:update --force }}

Voilà nous venons de crée nos différentes tables!



====Charger les données de basse====
Pour un bon fonctionnement de l'application, il faut charger les données de base, comme les couleurs, le type d'erreur, les rôles:
{{Avertissement | à chaque fois que vous faites cette étape, il vide la base de données.}}
il faut toujours être dans le dossier du site.
{{Console | php app/console doctrine:fixtures:load<br />
Careful, database will be purged. Do you want to continue Y/N ? Y}}
<br />
====trigger====
Notre logiciel à besoin d'envoyé des emails quand une erreur ou plus arrive, donc pour se faire il faut crée un Trigger avec un autre langage que pgsql,
donc on va déjà rajouté ce langage pour la bdd.
Donc on installe python pour postgres:
{{Console root| apt-get install postgresql-plpython-9.1}}
Ensuite, on le rajoute à notre bdd:

{{Console root| createlang plpythonu -h 127.0.0.1 -d Syslog  -U postgres -W}}
Pour que notre Trigger contact une page web il faut installer Requests de python, mais pour l'installer faut utilisé Pip
{{Console root| apt-get install python-pip}}
Grâce à Pip on passe à l'installation de requests:
{{Console root |  pip install requests}}


<br />
<br />
Maintenant nous passons à l'installation du Trigger il faut exécuter le script sql suivant dans la bdd.
Connectez-vous à la bdd pour cela.

<syntaxhighlight lang="bash">
﻿CREATE OR REPLACE FUNCTION process_mail()
  RETURNS trigger AS
$BODY$
import requests

if TD["new"]["priority"] <= 3:
    plpy.execute("INSERT INTO Mail (id) VALUES ("+str(TD["new"]["id"])+")")
    url= 'http://gdl.admin.pass.be/app.php/mail'
    requests.get(url)
$BODY$
LANGUAGE plpythonu VOLATILE;
CREATE TRIGGER Mail
BEFORE INSERT ON systemevents
    FOR EACH ROW EXECUTE PROCEDURE process_mail();

</syntaxhighlight>
Redémarrer Postgresql:
{{Console root|   service postgresql restart}}
on va pouvoir redémarrer le service rsyslog
{{Console root | service rsyslog start }} 
<br />

===Installation du graphisme ===
Pour que le site fonctionne bien les étapes suivantes sont importantes, car nous allons compiler notre css et placer notre JavaScript.

Pour se faire nous allons commencer par compiler notre fichier .less de bootstrap. Il fat être dans le dossier du site internet: /var/www/GDL
{{Console | php app/console braincrafted:bootstrap:generate}}

Nous venons de compiler maintenant il faut placer les différents éléments du site dans le dossier web, mais symfony s'occupe de tout pour nous:
{{Console | php app/console assetic:dump --env=prod}}

Et voilà nous venons de placer notre css.

===mode production===
Pour le mode production il faut juste nettoyer les fichiers de cache et les mettre en mode production pour que les erreurs soient stocker dans les fichiers log et non à l'écran de l'utilisateur.
{{Console | php app/console cache:clear}}

et maintenant, place le mode production:
{{Console |php app/console cache:clear --env<nowiki>=</nowiki>prod}}
<br />
===Crontab===
Maintenant, il faut réaliser 2 crontabs: 
Le premier va nous permettre d'être sûr que tous les emails sont correctement partis,
Le deuxième va nous permettre de vider la base de données tous les jours en fonctions de la durée de vie programmer dans le logiciel.

{{console | crontab -e}}
et on rajoute les 2 lignes suivantes:
<syntaxhighlight lang="bash">
﻿*/5 * * * * curl log.pass.be/app.php/mail
30 23 * * * curl log.pass.be/app.php/removeStat
</syntaxhighlight>

==Schéma==
===Schéma de la base de données===
[[Fichier: Gdl bdd.png|center]]

===schéma droit d'utilisation===
{| class="wikitable sortable center"
|-
! Nom du rôle !! Rôle !! accès au onglet !! autre type
|-
| Admin || ROLE_ADMIN || Donne accès à tout
|-
| Gestion utilisateur: Création d'un utilisateur  || ROLE_USER_C ||  Administration->Gestion des utilisateur ||
|-
| Gestion utilisateur: Voir les utilisateurs  || ROLE_USER_R ||  Administration->Gestion des utilisateur||
|-
| Gestion utilisateur: Modifier des utilisateurs  || ROLE_USER_U || ||donne accès au bouton modifié
|-
| Gestion utilisateur: Supprimer des utilisateurs  || ROLE_USER_D || ||Place le bouton supprimé un utilisateur
|-
| Gestion Groupe: Création d'un groupe  || ROLE_GROUPE_C ||  Administration->Gestion des groupe ||
|-
| Gestion Groupe: Voir les groupes  || ROLE_GROUPE_R ||  Administration->Gestion des groupe ||
|-
| Gestion Groupe: Modifier des groupes  || ROLE_GROUPE_U || ||donne accès au bouton modifié
|-
| Gestion Groupe: supprimer un groupe   || ROLE_GROUPE_D || || donne accès au bouton supprimé
|-
| Gestion LDAP: Importer des utilisateurs  || ROLE_LDAP_I || ||offre une vision sur les utilisateurs ldap
|-
| Gestion Configuration: Voir la configuration   || ROLE_CONFIGURATION_R || Configuration ||
|-
| Gestion Configuration: Modifier la configuration   || ROLE_CONFIGURATION_U || Configuration || bouton Enregistrer
|-
| Gestion Groupe d'ordinateur: Crée les groupes  || ROLE_GROUPE_ORDI_C  || Administration->Gestion groupe ordinateur ||
|-
| Gestion Groupe d'ordinateur: Voir les groupes   || ROLE_GROUPE_ORDI_R || Administration->Gestion groupe ordinateur ||
|-
| Gestion Groupe d'ordinateur: modifier les groupes    || ROLE_GROUPE_ORDI_U || || Bouton modifier
|-
| Gestion Groupe d'ordinateur: supprimer les groupes    || ROLE_GROUPE_ORDI_D || ||Bouton supprimer 
|-
|Voir les Logs   || ROLE_LOG  || onglet: gestion log ||
|-
|Voir les Stats  || ROLE_STAT  || Administration->Statistique ||
|-
|Gestion des droits sur les utilisateurs et groupes   || ROLE_DROIT_U || || Donne la liste des droits pour les ajoutés
|- 
|Default  || ROLE_DEFAULT || 
|}

[[Fichier: Menu.png|center]]

==Fonctionnement de l'application==
===Première connexion===

{{Avertissement | Pour se connecter avec le compte AdminM il faut être en mode développement donc pour cela allé dans le fichier /var/www/gdl/web/app_dev.php et rajouté votre adresse IP, une fois l'IP ajouté aller sur l'url du site: gdl.admin.pass.be/app_dev.php. <br />une fois les étapes faites, retiré votre Ip. }} 
Pour la première connexion sur le site il est conseillé de changer le mot de passe de l'utilisateur courant qui est non supprimable, pour cela: connecter vous avec l'utilisateur AdminM et le mot de passe de l'utilisateur.

[[Fichier: GDL1.png|center]]

Une fois la connexion effectuée, cliquer sur le pinceau pour modifier l'utilisateur.

[[Fichier: GDL2.png|center]]
Une fois que vous avez cliqué dessus vous avez un lien pour modifié le mot de passe de l'utilisateur une fois enregistrer connecté vous avec cet utilisateur, et voilà vous êtes administrateur du site internet.

===Fonctionnement général===
{{note| Les étapes qui suivent dépendent des droits que vous allez avoir, dans les explications nous avons tous les droits.}}<br />

====Connexion====
Je vais passez à l'explication du fonctionnement du site.<br />
Pour commencer, le site n'est accessible que pour les utilisateurs connectés. Donc il faut vous connecté avec votre compte local ou ldap. si première connexion il faut le faire avec le compte Admin et le mot de passe que vous avez défini au point précédent.  
[[Fichier: Gdl1.png|center]]
Une fois connecté vous allé arrivé à l'interface suivante qui vous signal que vous êtes bien connecté.
[[Fichier: Gdl2.png|center]]

<br />
Dès que vous êtes connecté avec un accès total au site vous allez pouvoir faire différentes actions de type gestion des utilisateurs,groupe, groupe d'ordinateur, ou la configuration du serveur avec la connexion à la base de données, au serveur ldap, au type de message

====Gestion des utilisateurs et groupe====
La gestion des utilisateurs et des groupes est relativement similaire, c’est pour cela que je vous présente la création d'un utilisateur et la modification de celui-ci pour les groupes c'est la même chose, mais juste les champs qui sont différents. La différence entre groupe et groupe d'ordinateurs, c'est que le groupe c'est pour les utilisateurs et donc on peut mettre des droits à un groupe qui donnera le droit à ces utilisateurs. Il est préférable de mettre des utilisateurs dans des groupes et placé les droits sur le groupe pour si vous devez réalisé des modifications sur des utilisateurs que se sois plus rapide. Pour voir les utilisateurs ou les groupes il faut allés sur la partie administration -> gestion des utilisateurs ou gestion des groupes. 
[[Fichier: Gdl3.png|center]]
Pour avoir accès à cette partie, il faut le droit à voir les utilisateurs ou les groupes.
Si vous avez les droits, vous allez arriver à cette partie:
[[Fichier: Gdl4.png|center]]
Sur le plus ou sur le lien ajouter un utilisateur vous y avez accès seulement si vous avez le droit à crée des utilisateurs, maintenant vous avez le droit de voir sans pouvoir crée. Si vous cliquez sur un des liens vous arriverez sur la page pour crée utilisateur à partir de 0.
Par contre pour les utilisateurs ldap il faut le droit import ldap pour les voir et les importer, des que vous les avez importés ils seront visibles sur la page de gestion des utilisateurs, mais vous ne pourrez que leur attribuer des droits ou des groupes, les supprimer et donc ils ne pourront plus se connecter, car un utilisateur peut se connecter que s’il est créé ou importer et que le compte soit actif (choix par défaut).  <br /><br />


J'arrive à la présentation des différents symboles du site: sur l'utilisateur, vous avez le premier (voir images) qui est pour voir un récapitulatif de l'utilisateur, ensuite vous avez un symbole pour un lien de modification de celui-ci, la poubelle c'est pour supprimer l'utilisateur, l’astérisque  c'est pour modifier le mot de passe de l'utilisateur, il faut le droit de modification des utilisateurs. Le dernier symbole c'est pour attribuer un groupe ou un droit en sachant qu'il faut le droit gérer les groupe et rôle donc si on ne peux pas modifier un utilisateur, mais que l'on a le droit à la modification des groupes et rôles, il est possible de les attribués. 
[[Fichier: Gdl5.png|center]]
Donc j'arrive à la présentation de la modification d'un utilisateur local, ici vous avez les différents champs qu'un utilisateur possédé, Nom, email, droit , groupe ... et une casse à cocher actif, si cette case n'est pas cochée l'utilisateur existera, mais ne pourra plus se connecter du coup il n'aura plus accès.  Les champs username doivent toujours être complétés avec plus de 2 caractères. 
[[Fichier: Gdl6.png|center]]

====Gestion des groupes d'ordinateurs====
La gestion des groupes d'ordinateurs va nous permettre de les classés par groupe pour les filtres et aller plus vite. C’est aussi la que l'on configure quel serveur vas envoyé un email lors d'un certain type d'erreur. l'image montre le listing des groupes avec les actions possibles nous allons crée un groupe:
[[Fichier: Gdl7.png|center]]
Alors lors de la création nous devons compléter les champs, les champs textes sont obligatoires, ensuite vous avez la possibilité d'attribuer les serveurs au groupe avec un listing de tous les serveurs qui ont loggé sur le moment.
Les champs suivants ne sont obligatoires que dans 1 cas si on coche la case mail, la case mail va permettre de dire que tous les serveurs qui sont dans le groupe doivent envoyer un mail si un type d'erreur se produit.
<br />
Le champ suivant définit à quel groupe(s) d'utilisateur(s) on envoie les emails. 
<br />
<br />
et pour finir on choisi le type d'erreur en sachant que si on prend erreur il prend tous ceux du dessus.   
[[Fichier: Gdl8.png|center]]

====Log====
L'image qui suit présente la vue des logs avec son filtre. Vous pouvez filtrer vos log en fonction d'un ou plusieurs serveurs, groupe de serveur et/ou une priorité. Vous pouvez aussi choisir le nombre de log par page et définir la période à laquelle vous souhaitez regarder.

<br />
<br />
les dates: 4 possibilités <br />
1) désactivé: il prend tous les logs en bdd.
2) =: il prend tous les logs à l'heure exacte que vous demandé.
3) <: il prends les logs avant la date
4) between: il prend les logs dans la période donnée. 
[[Fichier: Gdl13.png|center]]

====Statistique====

Les statistiques vous pouvez affecter un filtre aussi, et le filtre peux voyager entre la gestion de log et les statistiques.  Si vous allez sur une autre page, le filtre est supprimé.
Le bouton reset permet de remettre le filtre à 0.
<br />
Pour chaque recherche dans les stats, vous allez avoir d'office tous les serveurs pour garder une vue globale, si vous sélectionnez un groupe d'ordinateur vous allez avoir une vignette pour le groupe, et ensuite vous aurez une vignette pour tous les ordinateurs sélectionnés ou appartenant au groupe.   
[[Fichier: Gdl14.png|center]]

====Configuration====

=====Base de données=====
Il est donc possible de configurer la base de données, et de changer les informations de celle-ci.
Pour commencer vous devez choisir le driver de la base de données, soit pour mysql ou pour postgresql, ensuite l'adresse du serveur qui peut être distant, le port si vous ne remplissez pas le champ il prendra le port par défaut.
Ensuite il faut choisir la database, attention c'est Rsyslog qui la crée.
Le nom de l'utilisateur de la bdd et le mdp.
Si vous cliquez sur le bouton test, il va devenir rouge ou vert en fonction de la réussite de connexion, en fonction des paramètres rentrés.
<br />
<br />
{{Avertissement | des que vous cliquer sur enregistrer l'application va logué une alerte pour signaler qu'il y a eu une modification du système. }} 
{{Avertissement| Il est impossible de modifier la base de données si la connexion ne fonctionne pas}}
[[Fichier: Gdl9.png|center]]

=====LDAP=====
Configuration de LDAP, même chose que pour la db il faut lui spécifier quel serveur contacter pour la connexion de nos utilisateurs. 
Ensuite il prend le port du serveur, LDAP dn c'est le nom de domaine avec l'ou ou je peux trouvé les utilisateurs de LDAP.
<br />
LDAP filtre, lui permet de faire un filtre si on souhaite tous le contenue dans l’unité d'organisation on place juste une * si l'on veut filtrer sur un objet on place se que doit contenir l'objet.
Il est possible de tester la connexion aussi avec le bouton test, il ne vérifie pas le filtre, donc si votre filtre est mauvais vous le allez le voir lorsque vous souhaité importer des utilisateurs.
Et c'est la même chose une alerte est faite lors de la modification de celui-ci.
[[Fichier: Gdl10.png|center]]

=====Mail=====
Il est donc possible dans configuration -> mail de modifier le template du mail qui est envoyé lors d'une erreur, avec une prévisualisation du mail possible. Il utilise du TWIG,
les balises utilisables sont données sur la même page.
[[Fichier: Gdl11.png|center]]

Voici un rendu de la prévisualisation avec moyen de modifier directement en dessous
[[Fichier: Gdl15.png|center]]

=====Serveur=====
dans la partie Configuration-> serveur il est possible de configurer la durée de vie d'un log, et si vous cliquer sur vider la bdd il va vider la base de données manuellement et pas attendre le crontab, mais il va vider en fonction de la durée de vie sélectionner.
[[Fichier: Gdl12.png|center]]

== Troubleshooting ==
===Page blanche===
Si vous rencontrez un problème de page blanche sur le serveur principalement à la première connexion sur la page des statistiques ou sur la page d'affichage des log c'est dû au faite qu'elles ont besoin de beaucoup de mémoire pour traiter les données de la nuit du coup rajouté de la mémoire via le fichier php.ini. et redémarrer le serveur. 
{{ Console root | nano /etc/php5/apache2/php.ini}}
<pre>
memory_limit = 512M
</pre>
{{ Console root | service apache2 stop}}
{{ Console root | service apache2 start}}<br />

et vous pouvez vider la cache de de l'application pour cela :
{{console | cd /var/www/gdl}}
et faites la commande pour vider la cache:
{{Console root| php app/console cache:clear --env=prod}}
{{Avertissement | l'erreur est normalement corrigée, car il prendra maximum les 100 000 premiers log lors de la génération }}
