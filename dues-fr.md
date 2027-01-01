# Politique de confidentialité

*Dernière mise à jour : 31 décembre 2026*

Cette politique s’applique à Dues, une application Android de suivi des factures et des abonnements.

- **Application :** Dues : factures et abonnements
- **Développeur :** ABCDARIO
- **Courriel :** privacy@abcdar.io

## 1. En bref

- Ce que vous entrez dans Dues est enregistré sur votre téléphone. Nous n’avons aucun serveur et ne le recevons jamais.
- Il n’y a ni compte ni publicité.
- Dues envoie des événements d’utilisation anonymes, comme « une facture a été ajoutée » ou « les paramètres ont été ouverts », pour nous aider à savoir comment l’application est utilisée, et à peu près où. Ils peuvent inclure une catégorie, mais jamais les noms, les entreprises, ce que vous payez ni quand. L’application vous montre les derniers, et vous pouvez les désactiver.
- Dues ne se connecte jamais à votre banque ni aux entreprises que vous payez.
- L’application se connecte à Internet pour quatre choses : les logos des entreprises, les taux de change, les achats Google Play et ces événements.
- L’application n’envoie jamais vos prix, vos dates de paiement ni vos notes par Internet.

## 2. Renseignements enregistrés sur votre téléphone

Dues enregistre ce que vous entrez : le nom de vos factures et de vos abonnements, les sites web, les prix, les dates de paiement, les catégories, les notes, l’historique des prix et vos paramètres, y compris votre jour de paie si vous l’indiquez. L’application conserve aussi les logos téléchargés, les derniers taux de change et le fait que vous ayez acheté ou non l’accès à vie.

L’application désactive la sauvegarde infonuagique automatique d’Android. Vos données ne sont donc pas copiées dans votre compte Google de cette façon.

## 3. Renseignements envoyés par Internet

Comme tout service en ligne, chaque service ci-dessous peut voir l’adresse IP d’où vient une demande, ainsi que des détails techniques de base comme la version d’Android.

### Logos des entreprises (Brandfetch)

Pour afficher un logo, Dues le demande à Brandfetch à partir de l’adresse du site web de l’entreprise, par exemple netflix.com. C’est le cas pour les factures et les abonnements que vous ajoutez avec un site web et pour les entreprises affichées à l’écran d’ajout. Certains logos sont intégrés à l’application et ne nécessitent aucune demande. Brandfetch peut donc voir quels logos ont été demandés à partir de votre adresse IP.

Si vous choisissez de chercher une entreprise en ligne, le nom que vous avez tapé est envoyé à Brandfetch.

Ces demandes ne contiennent ni vos prix, ni vos dates, ni vos notes. Vous pouvez désactiver **Logos des entreprises** dans les paramètres. La recherche en ligne est alors désactivée aussi, et plus rien n’est envoyé à Brandfetch.

### Taux de change (Frankfurter)

Environ une fois par jour, quand vous utilisez l’application, Dues télécharge les taux de change de Frankfurter. La demande est la même pour tout le monde et ne révèle rien sur vos devises, vos factures ou vos abonnements.

### Achats (Google Play)

Google Play s’occupe de l’achat unique. Nous ne recevons pas les renseignements de votre carte. Google nous montre des renseignements sur la commande, comme son numéro, la date, le prix et le pays. Le logiciel de facturation de Google, qui fait partie de l’application, peut aussi envoyer à Google des renseignements techniques sur son fonctionnement.

Dues vérifie auprès de Google Play, sur votre téléphone, si vous avez acheté l’accès à vie. Nous n’envoyons pas votre achat à un serveur qui nous appartient.

### Événements d’utilisation (Mixpanel)

Dues envoie des événements d’utilisation à Mixpanel, un service d’analyse, pour nous aider à savoir quelles parties de l’application servent et où elle peut être améliorée.

Jusqu’à la version 1.0.6, il y en a cinq, chacun envoyé une seule fois au maximum : l’application est ouverte pour la première fois, une première facture ou un premier abonnement est ajouté, un jour de paie est défini, l’écran de paiement est ouvert et l’accès à vie est acheté.

À partir de la version 1.0.7, Dues envoie aussi un événement chaque fois que vous :

- ouvrez l’application ou l’un de ses écrans
- ajoutez, modifiez, annulez, reprenez ou supprimez une facture ou un abonnement, ou inscrivez un paiement
- ouvrez la page d’annulation d’une entreprise depuis l’application (sans dire laquelle)
- changez un réglage, ou enregistrez ou restaurez une sauvegarde
- ouvrez l’écran de paiement, commencez un achat, ou le terminez, l’annulez ou le voyez échouer
- demandez à un assistant de votre téléphone d’ajouter ou de modifier une facture

Chaque événement contient son nom, l’heure, la version de l’application et un identifiant aléatoire créé pour cette installation. À partir de la version 1.0.7, les événements autres que ces cinq premiers peuvent aussi contenir :

- si vous avez l’accès à vie, votre devise par défaut, le nombre de factures et d’abonnements actifs que vous suivez, et si les rappels, les logos, l’accès des assistants et un jour de paie sont activés
- pour une facture ou un abonnement : sa catégorie (comme « maison » ou « santé »), sa fréquence, et s’il s’agit d’un essai ou d’un montant variable
- pour un réglage : votre choix, comme le thème ou le nombre de jours d’avance des rappels
- pour un achat : le prix de l’accès à vie, sa devise, la durée approximative du paiement et, s’il a échoué, la raison
- les étiquettes de campagne du lien qui vous a mené à la boutique, comme « reddit », que Google Play transmet à l’application

Les événements ne contiennent jamais le nom de vos factures, de vos abonnements ou des entreprises, ce que vous payez, les dates de paiement, la date de votre jour de paie ni les notes. L’identifiant aléatoire ne provient ni de votre téléphone, ni de votre compte Google, ni de ce que vous avez entré, et nous n’utilisons pas d’identifiant publicitaire.

À partir de la version 1.0.4, Mixpanel se sert de l’adresse IP d’où provient chaque événement pour ajouter une ville, une région et un pays approximatifs, afin que nous sachions où Dues est utilisée. Mixpanel indique ne pas conserver l’adresse IP elle-même. Dues ne demande jamais la position de votre téléphone. Mixpanel conserve ces renseignements aux États-Unis.

Le premier événement est envoyé à la première ouverture de l’application. À partir de la version 1.0.3, vous pouvez désactiver ces événements à tout moment sous **Utilisation anonyme**, dans les paramètres : plus rien n’est envoyé, et ceux qui attendaient encore sont supprimés. Le même écran présente les événements de votre téléphone (à partir de la version 1.0.7, ces cinq premiers et les 100 derniers des autres), avec l’heure, les données exactes envoyées par votre téléphone et votre identifiant aléatoire, et garde cette liste après la désactivation. Désinstaller Dues, ou effacer ses données, supprime l’identifiant de votre téléphone.

## 4. Rappels

Si vous activez les rappels, votre téléphone les crée lui-même. Ils affichent le nom et le prix de la facture ou de l’abonnement et peuvent être visibles sur l’écran de verrouillage, selon les paramètres de votre téléphone. Si vous masquez les montants dans l’application, les rappels masquent aussi le prix.

## 5. Sauvegardes

Dues crée une sauvegarde seulement quand vous le demandez. Vous choisissez où enregistrer le fichier. Si vous choisissez un dossier infonuagique, ce fournisseur le conserve selon sa propre politique.

**Le fichier de sauvegarde n’est pas chiffré.** Toute personne qui peut l’ouvrir peut le lire : gardez-le en lieu sûr. Dues signe le fichier pour savoir s’il a été modifié après son enregistrement et refuse de restaurer un fichier modifié.

## 6. Services qui reçoivent des données

Ces entreprises traitent les données selon leurs propres politiques :

- [Brandfetch](https://brandfetch.com/) : logos et recherche d’entreprises
- [Frankfurter](https://frankfurter.dev/) : taux de change
- [Google](https://policies.google.com/privacy) : achats Google Play
- [Mixpanel](https://mixpanel.com/legal/privacy-policy/) : événements d’utilisation

Nous ne vendons pas vos données et ne les communiquons à personne d’autre.

## 7. Conservation et suppression de vos données

Vos données restent sur votre téléphone jusqu’à ce que vous les supprimiez. Vous pouvez supprimer une facture ou un abonnement dans l’application à tout moment. Désinstaller Dues, ou effacer ses données dans les paramètres d’Android, supprime tout ce que l’application a enregistré sur le téléphone. Les sauvegardes enregistrées ailleurs y restent jusqu’à ce que vous les supprimiez.

Nous n’avons aucune copie de ce que vous avez entré dans Dues : nous ne pouvons donc pas le récupérer, le consulter ni le supprimer pour vous.

Les événements déjà envoyés restent dans notre compte Mixpanel. Ils ne portent qu’un identifiant aléatoire : nous ne pouvons pas savoir lesquels viennent de vous, sauf si vous nous donnez cet identifiant. Pour les faire supprimer, envoyez-nous par courriel l’identifiant affiché sous **Utilisation anonyme** dans les paramètres. Copiez-le avant de désinstaller Dues, car il ne pourra pas être récupéré ensuite.

## 8. Sécurité

Les demandes envoyées à ces services sont chiffrées pendant leur transmission. Sur votre téléphone, vos données sont protégées par le système de stockage des applications d’Android et par le verrouillage de l’écran. Aucune méthode de stockage n’est totalement sûre.

## 9. Enfants

Dues ne s’adresse pas aux enfants, et nous ne recueillons pas sciemment de renseignements personnels à leur sujet.

## 10. Modifications

Si cette politique change, nous mettrons à jour la date au début du document. Si l’application commence à recueillir ou à envoyer autre chose, nous mettrons cette politique à jour avant la sortie de la version concernée.

## 11. Nous joindre

Pour toute question sur la confidentialité, écrivez à privacy@abcdar.io. Si vous nous écrivez, nous utilisons votre adresse courriel et votre message uniquement pour vous répondre.
