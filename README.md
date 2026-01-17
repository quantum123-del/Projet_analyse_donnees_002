# Projet_analyse_donnees_002


## -------ANALYSE DES DONNEES DE VENTE D'UNE SOCIETE DE SMATPHONES---------

## PROBLEMATI METIER
	
	Une entreprise spécialisée dans la vente de smartphones souhaite suivre les performances de ses produits afin de répondre à un ensemble de questions critiques pour sa stratégie commerciale.

# PROBLEME

Nous allons nous baser sur les donnees annuele de vente d'une entreprise  //societe de smartphones et gadgets:

On a quelques questions qui ont ete pose par le client, aux quelles nous devons repondre eventuellement:

1. - Quel est le mois durant leque nous avons realise le meilleur chiffre d'affaire ?
2. - Dans quelle ville nous avons enregistre un maximum de commandes ? // Sa aussi sa donne lieu a plusieurs decisions
3. - En quelle moment doit on faire une campagne publicitaire pour avoir plus de ventes ?  
4. - Quel produit se vend le plus ? // pouquoi ce produit la ?
5. Quel est la combinaison des produits le plus vendu ?

## OBJECTIF
L'objectif de cette analyse est d'évaluer les données de vente d'une entreprise de smartphones pour l'aider à prendre des décisions éclairées basées sur des données solides.

## DESCRIPTION

Nous réalisons cette analyse en utilisant Jupyter Notebook avec Python, et en traitant un ensemble de données de ventes pour l'année 2019. Nous appliquerons diverses méthodes d'analyse de données pour répondre aux questions posées. Les résultats seront visualisés à l'aide de graphiques et de statistiques.

## TABLE DES MATIERES

- [INSTALLATION](#INSTALLATION)
- [DONNEES](#DONNEES)
- [PRETRAITEMENT DES DONNEES](#PRETRAITEMENT_DES_DONNEES)
- [MODELISATION](#MODELISATION)
- [RESULTATS](#RESULTATS)
- [CONCLUSION](#CONCLUSION)
- [LIMITATIONS](#LIMITATIONS)
- [CONTRIBUER](#CONTRIBUER)
- [CONTACT](#CONTACT)
- [REFERENCES](#REFERENCES)

# INSTALLATION

Pour mener à bien cette analyse, il faut :

1.	Un ordinateur fonctionnel.
2.	Installer la dernière version d'Anaconda, qui inclut Jupyter Notebook et un compilateur Python3 à jour.

# DONNEES

Les données proviennent de fichiers au format CSV que nous avons récupérés depuis un dépôt GitHub. Ces fichiers contiennent un registre des ventes de l'entreprise durant l'année 2019.

# PRETRAITEMENT DES DONNEES

Nous avons recuper les donnees sous un format 'csv' compacte, sans aucune mise en forme prealable de registre de vente de telephone. A l'aide du language python nous avons eu a faire:
.	Une mise en forme en separant les donnees etiquettees par colones, en fin d'ameliore la visibiliter. 
.	Ajouter les colonnes en fonction du besion. 
.	Modifier le format de la date. 
.	Nous avons supprimer toutes les lignes de donnees dont la valeur d'un etiquette etait en manque.

# MODELISATION

Pour modelise et observer les ventes, nous avons utilise des methodes statistiques de rendu graphique grace a des methodes et fonctions python (regroupement,trie,selection...).
.	Diagrammes a barres pour compare les ventes de produits realise entre les mois de l'annee 2019, voir la ville ou il y a eu le plus de vente, voir le produit le plus vendu dans la boutique.
.	Courbe pour observer les heurs, moments ou il y a le plus de ventes, pour faire de la publicite.
.	Un combine de diagramme et de courbe pour voir que cout d'un article peut impacter sur sa consommation donc son achat.
.	Un diagramme a secteur faisant etat des porduits les ayant les plus grandes part de vente dans l'entreprise.

# RESULTATS

Les resultats vont repondre a l'ensemble des questions pose par le client plus haut.

Reponse 1: D'apres le resultas de notre premier analyse on conclus que durant l'annee 2019 le mois de Decembre a un chiffre de vente tres eleve par rapport aux autres en raison des festivites de fin d'annees.

Reponse 2: Apres analyse on peut conclure que la ville ayant realise le plus de commande est la ville de "Sans Francisco", de facons explosive, et la ville ayant le moins de commande est Austin(C'est une piste a exp).

Reponse 3: Les analyses montrent que le pic de commandes survient entre 11 h et 12 h, ainsi qu'entre 18 h et 19 h. Ces créneaux sont propices pour des campagnes publicitaires.

Reponse 4: Les produits les plus vendus incluent des câbles de charge, des écouteurs et des smartphones spécifiques. Les analyses des prix montrent que les produits moins chers se vendent mieux que les plus coûteux.

S'il on veut comprendre en peut plus, pourquoi ces produis ce vendent le plus ? 
la on va regarde le prix des produits le plus vendu...

les produits qui sont chers ne sont pas tres vendu, et ceux qui ne sont pas cher sont tres vendu.

Reponse 5: la combinaisons des produits les plus vendu

apres notre analyse les listes different produis

iPhone,Lightning Charging Cable         882
Google Phone,USB-C Charging Cable       856
iPhone,Wired Headphones                 361
Vareebadd Phone,USB-C Charging Cable    312
Google Phone,Wired Headphones           303


# CONCLUSION

L'analyse des données de vente révèle des insights précieux pour la stratégie commerciale de l'entreprise. En se concentrant sur les villes, les produits, et les périodes de forte demande, l'entreprise peut positionner efficacement ses efforts marketing.

# LIMITATION

L'une des limitations de cette analyse réside dans la connaissance de toutes les méthodes de traitement en Python. Une formation ou des ressources supplémentaires seraient bénéfiques.

# CONTRIBUER

Nous invitons toute personne intéressée à contribuer à cette analyse ou à proposer des améliorations à se joindre à nous.

# CONTACT

- Email:  sylvain.amba@facsciences-uy1.cm

# REFERENCES

Ressources et tutoriels disponibles sur YouTube et autres plateformes d'apprentissage


