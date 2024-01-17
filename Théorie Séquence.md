# Kerberos - Théorie Séquence

## Table des matières

[Buts et Fonctionalités](https://github.com/CrazyKarpet/KerBeauGosse/wiki/Th%C3%A9orie-S%C3%A9quence#but--fonctionnalit%C3%A9s)

[Terminologie et Ports](https://github.com/CrazyKarpet/KerBeauGosse/wiki/Th%C3%A9orie-S%C3%A9quence#terminologie)

[Séquence Simplifiée](https://github.com/CrazyKarpet/KerBeauGosse/wiki/Th%C3%A9orie-S%C3%A9quence#s%C3%A9quence-simplifi%C3%A9)

[Séquence Détaillée](https://github.com/CrazyKarpet/KerBeauGosse/wiki/Th%C3%A9orie-S%C3%A9quence#s%C3%A9quence-d%C3%A9taill%C3%A9e)

### But & Fonctionnalités

```markdown

- Les mots de passe ne sont jamais envoyés a travers le réseau
- Les clés de chiffrage ne sont jamais directement echangées
- L'utilisateur et l'application peuvent s'authentifier l'un l'autre
- Beaucoup l'organisations l'utilisent comme base pour le SSO(Signle Sign On)
```

### Terminologie

```markdown
Kerberos Realm : Domaine dans lequel Kerberos peut opérer, peut il y en avoir plusieurs et les interconnecter

Principal : Identitée unique (utilisateur ou service)
	User : Client/User
	Service : Ressource mise à dispo du client (Application, 	 Serveur de fichiers, etc.)

KDC : Key Distribution Center
AS : Authentification Server
TGS : Ticket Granting Server

TGT : Ticket Granting Ticket
ST : Service Ticket

Type de messages : Authenticators | Tickets
```

### Ports 

```markdown
88 TCP : Ticket Serice (TGS)
88 UDP : 
749 TCP : (Kadmin) MIT [TGT]
4444 UDP : Ticket COnversation Service
464 UDP : (Kpass)
```

## Séquence Simplifié

![KRB5-1](assets/KRB5-1.png)

```markdown
# User to Authentifiaction Server : 
On commence avec l'utilisateur qui envoie un message non chiffré à l'AS (Authentification Server),
demandant l'accès a un service

# Authentification Server to User :
Le AS valide que la demande vient d'un utilisateur connu (dans ça DataBase/Cache) et gènere un TGT, 
qui est renvoyé a l'utilisateur, en plus d'un message chiffré avec la user secret key

# User to Ticket Granting Server :
L'utilisateur déchiffre le message avec leur secret key, et en génère des nouveau, qu'il envoie avec le TGT au TGS.

# Ticket Granting Server to User : 
Le TGS déchiffre le TGT, effectue quelques validations et genère un ST(Service Ticket), 
le ST ainsi qu'un autre message, qui est renvoyé a l'utilisateur

# User to Service : 
Le user décrypte le message. L'utilisateur crée ensuite un message "Authenticator" et l'envoie en plus du ST 
au Service. Le service fait son déchiffrage et validation et crée un message "Authenticator" final.

# Service to User : 
Ce message "Authenticator" final est renvoyé a l'utilisateur.
```



```
Tout ces messages permettent a l'utilisateur et au serveur de s'authentifier l'un l'autre et distribuer 
de manière sécurisée une clé de session du service symétrique
```

## Séquence détaillée

![KRB5-2](assets/KRB5-2.png)

### User to Authentification Server

```markdown
# User to Authentifiaction Server : 
On commence avec l'utilisateur qui envoie un message non chiffré à l'AS (Authentification Server), 
demendant l'accès a un service

Le message contient plusieurs variables :

- User Name / ID : Nom d'utilisateur dans la DB Kerberos

- Service Name / ID : Services disponibles pour ce login avec KRB, dans cet exemple, un CRM

- User IP address : Peut être une, plusieurs ou vide, car Kerberos n'a pas besoin de cette information mais 
c'est fortement recommandé de l'utiliser

- Requested lifetime for TGT : Demande de la durée de vie du - 

- TGT par le user, peut être ignoré par le Serveur KRB selon ça config
```

![image-20240115102906064](assets/image-20240115102906064.png)

```markdown
La première chose que le AS regarde est le User Name/ID, le AS fesant partie du KDC, a une liste de tout les 
utilisateurs et leur client secret keys, et donc il check que le user ID est dans la liste, il copie la 
client secret key pour la suite.
```

![image-20240115114013531](assets/image-20240115114013531.png)

### Authentification Server to User

```markdown
# Authentification Server to User :

Une fois la validation effectuée, le AS crée 2 nouveau messages

Un premier message qui contient : 
- TGS Name /ID : Le nom du ticket granting server
- Timestamp : Le temps / heure a laquelle la demande a été effectuée
- Lifetime : Le temps de vie du message

Ensuite nous avons le TGT (Ticket Granting Ticket)
- User Name/ID : Le même que dans le message initial
- TGS Name /ID : Le nom du ticket granting server, le même que au dessus
- Timestamp : Le même que le message
- User IP address : Recuperé du message initial
- Lifetime for TGT : Temps de vie du ticket granting ticket
```

```
L'AS ajoute ensuite une TGS Session Key, une simple clé symétrique generée aléatoirement

Ensuite chaque message est chiffré
Le premier message est chiffré en utilisant la Client Secret Key
Le TGT est chiffré avec la TGS Secret Key.
```

![image-20240115114748296](assets/image-20240115114748296.png)

```
Ces 2 messages chiffrées sont ensuite envoyés au user, l'user a besoin de déchiffrer le premier message en 
générant leur Client Secret Key, cela est effectué lors ce que ils rentrent leur mot de passe. Kerberos 
passe le mot de passe dans un Hash précis afin d'obtenir regénerer la secret key du user. 
Si le mot de passe rentré est faux, le message ne serait pas déchiffré.
```

![image-20240115115021313](assets/image-20240115115021313.png)

```
Si le déchiffrage est un succès, l'user a maintenant accès au TGS Name/ID ainsi que la TGS Session Key.
Cela dit le user ne peut pas déchiffrer le TGT, car il n'y pas la TGS Secret Key.
```

```
Le user donc crée 2 nouveau messages.

Un message en texte non chiffrée qui indique :
- Service Name/ID : Le nom du service auquel on veut accèder
- Requested lifetime for ticket : Le temps de vie demandé pour le Service Ticket

Le 2ème message est le "User Authenticator" qui contient :
- Le User Name/ID : Même que au dessus 
- Timestamp : Temps de création de ce message
Ce deuxième message est chiffré en utilisant la TGS Session Key que l'user a obtenu quand il a déchiffré
le premier message dans l'étape du dessus.
```

![image-20240115115556686](assets/image-20240115115556686.png)

### User to Ticket Granting Server

```markdown
# User to Ticket Granting Server :

Une fois que ces messages sont près, ils sont envoyés  au TGS, il commence par regarder le message non chiffré 
pour le Service Name/ID et vérifie que il est bien dans KDC/TGS.
```

![image-20240115115932815](assets/image-20240115115932815.png)

![image-20240115120033749](assets/image-20240115120033749.png)

```
Si le service est dans la liste, le TGS copie la Service Secret Key, qui sera utilisée plus tard.
```

```
Ensuiet le Ticket Granting Server, déchiffre le TGT en utilisant sa TGS Secret Key qu'il posséde.
```

![image-20240115120313056](assets/image-20240115120313056.png)

```
Une fois que le TGT est déchiffré, le TGS a maintenant accès a la TGS Session Key. 
Qu'il utilse pour déchiffrer le User Authenticator.
```

![image-20240115154510566](assets/image-20240115154510566.png)

```markdown
Une fois ces 2 messages déchiffrés le TGS commence son processus de validation.
Il commence par vérifier le User Name/ID, il regarde donc si il est identique dans le TGT et le Authenticator.
Il vérifie ensuite le Timestamp des 2 messages, en règle généralle, Kerberos est configuré pour tollérer 
une différence de 2 min entre les Timestamps.
Il compare aussi l'IP du TGT par rapport au user qui a émis la demande, si ce champ est rempli.
Il vérifie ensuite que le TGT est bien valable avec le Lifetime.
```

![image-20240115154842070](assets/image-20240115154842070.png)

```markdown
Si toutes ces vérifications passent, le TGS effectue une étape en plus.
Le TGS garde un cache des User Authenticator reçus récemment.
La vérification donc regarde si le User Authenticator n'est pas déjà dans le cache.

Cette vérification a pour but de protéger contre les demandes à répetition.

Si l'Authenticator n'est pas dans le cache, il est ajouté.
```

![image-20240115155224824](assets/image-20240115155224824.png)

### Ticket Granting Server to User

```markdown
# Ticket Granting Server to User

Une fois cette séquence terminée, le TGS commence a faire ces messages qu'il va envoyer a l'user
```

```markdown
Le premier message contient : 
- Le Service Name/ID : (CRM)
- Le Timestamp du message
- Le lifetime (Same as TGT)
```

```
Le 2ème message est le ST ou Service Ticket, il contient :
- Le User Name/ID
- Le Service Name/ID
- Le timestamp
- Le User IP address
- Le Lifetime for Service Ticket
```

![image-20240115155721573](assets/image-20240115155721573.png)

```
Le TGS ensuite génére la clé de session du service symétrique et l'ajoute au 2 messages.
```

```
Avant de les envoyer les messages sont chifférs avec la TGS Session Key et le Service Secret Key.
```

### User to Service

> Vidéo 12 min ~ par ici

```
Ces messages chiffrés sont ensuite envoyés a l'utilisateur. Qui peut déchiffrer le premier message car 
il possède la TGS Session Key qu'il a reçu de l'AS.
```

![image-20240115160228245](assets/image-20240115160228245.png)

```markdown
Le premier message est donc déchiffré par le user avec la TGS Session Key.
Dans ce message il y a la Service Session Key, qu'il utilise pour chiffrer un nouveau message qui contient
le User Name/ID ainsi qu'un nouveau Timestamp
```

![image-20240115160312306](assets/image-20240115160312306.png)

```
L'utilisateur ne peut pas déchiffrer le ST car il ne posséde pas la Service Secret Key.
Il envoie donc le ST ainsi que le nouveau Authenticator au Service.
```

![image-20240115160552725](assets/image-20240115160552725.png)

```
Le Service reçoit donc ces 2 messages, il déchiffre le Service Ticket avec sa Service Secret Key.

Une fois que ça c'est fait, il utilise la Service Session Key présente dans ce premier message, 
pour déchiffrer l'Authenticator.
```

![image-20240115161434836](assets/image-20240115161434836.png)

```
Une fois que ces 2 messages sont déchiffrés, le service commence ça validation de ce qu'ils contienent.

En premier il vérifi que le User Name/ID dans le Service Ticket et User Authenticator sont identiques.
Il vérifi aussi le Timestamp, comme précedament, une différence d'environ 2 min est tolerée par Kerberos
Il vérifie l'IP dans le ST et celle de user duquel il a reçu la demande.
Il vérifi aussi que le ST n'est pas expiré avec son Lifetime for Service Ticket.
```

![image-20240115161821828](assets/image-20240115161821828.png)

```
Si toutes ces vérifications passent, le Service effectue une étape en plus.
Le Service garde un cache des User Authenticator reçus récemment, comme le TGS.
La vérification donc regarde si le User Authenticator n'est pas déjà dans le cache.

Cette vérification a pour but de protéger, a nouveau, contre les demandes à répetition.

Si l'Authenticator n'est pas dans le cache, il est ajouté.
```

![image-20240115162155728](assets/image-20240115162155728.png)

```
Ensuite le Service a besoin de créer son propre Authenticator pour l'envoyer a l'utilisateur.
Similaire au User Authenticator, il contient :
- Le Service Name /ID : (CRM)
- Timestamp : Le temps auquel le message a été géneré
```

![image-20240115162452652](assets/image-20240115162452652.png)

```
Ce message est ensuite chiffré en utilisant la Service Session Key, qui était dans le Service Ticket.

Ce Service Authenticator est ensuite envoyé a l'User
```

### Service to User

![image-20240115162623680](assets/image-20240115162623680.png)

```markdown
# Service to User

L'utilisateur a donc besoin de déchiffrer ce message avec la Service Session Key qu'il a reçu du TGS.
```

![image-20240115162806502](assets/image-20240115162806502.png)

```
L'user vérifie donc que le Service Name qu'il reçoit est bien celui qu'il a demandé.
Cela conclu donc l'authentification mutuelle de l'user et service.

L'utilisateur vérifie aussi le timestamp afin de confirmer que ça a été crée il y a moins de 2 min.
```

```
Comme le TGS et le Service, l'utilisateur lui aussi garde un cache, comme l'user a mutuellement authentifié
le service, il va garder en cache une copie chiffrée du Service Ticket pour une utilisation future.
```

![image-20240115163221595](assets/image-20240115163221595.png)



## Séquence finale détailée

![KRB5-2](assets/KRB5-2.png)



