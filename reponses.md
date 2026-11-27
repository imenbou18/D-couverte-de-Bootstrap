# Réponses – TP Bootstrap « Fiche patient »

**Nom, prénom :imen bouzid/ elaa kechiche/ yosr zbidi /cigbm2 tis

## Étape 1

**1. Pourquoi faut-il copier le code d'intégration depuis la documentation officielle plutôt que depuis un forum ou un ancien TP ?**

Pour avoir un code à jour, compatible avec la version utilisée et éviter les erreurs d'intégration.

**2. À quoi sert l'attribut `integrity=` ? Et `crossorigin="anonymous"` ?**

- `integrity` permet de vérifier que le fichier téléchargé n'a pas été modifié.
- `crossorigin="anonymous"` permet de charger une ressource externe sans envoyer les informations d'identification de l'utilisateur.

## Étape 3

**3. Que se passe-t-il quand la fenêtre devient plus étroite que 768 px ? Quelle classe provoque ce comportement ?**

Les deux cards passent l'une sous l'autre et occupent toute la largeur de l'écran. C'est la classe `col-md-6` qui définit ce comportement à partir de 768 px.

## Étape 4

**4. À quoi sert la classe `table-responsive` ? Comment le vérifiez-vous dans le navigateur ?**

Elle permet de faire défiler le tableau horizontalement lorsque l'écran est trop petit. On peut le vérifier en réduisant la largeur de la fenêtre du navigateur.

## Étape 5

**5. Pourquoi chaque `<label>` possède-t-il un attribut `for` qui correspond à l'`id` d'un champ ?**

Pour associer le label à son champ correspondant. Ainsi, lorsqu'on clique sur le label, le curseur se place directement dans le champ.

## Bilan

**6. Citez deux avantages et une limite de Bootstrap par rapport à du CSS écrit à la main.**

Deux avantages :
- Il permet de gagner du temps grâce aux classes et composants déjà prêts.
- Il facilite la création de pages responsives adaptées aux différents écrans.

Une limite :
- La personnalisation peut être plus limitée et nécessite parfois de modifier les styles par défaut pour obtenir un design particulier.
