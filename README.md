# 777 Football Store ⚽

[Découvrir la boutique](https://mohamedarouhi13-cyber.github.io/777/) · [Ouvrir le panier](https://mohamedarouhi13-cyber.github.io/777/panier.html)

777 Football Store est une démonstration de boutique en ligne spécialisée dans les chaussures de football. Le catalogue regroupe 90 modèles selon la surface de jeu. Chaque collection présente 18 paires avec une photo, une description et un prix en dirhams marocains.

## Aperçu de la boutique

| Ordinateur | Mobile |
| :---: | :---: |
| [![Accueil sur ordinateur](docs/desktop.jpg)](docs/desktop.jpg) | [![Accueil sur mobile](docs/mobile.jpg)](docs/mobile.jpg) |

## Choisir sa collection

| Terrain de jeu | Collection |
| --- | --- |
| Pelouse naturelle sèche | [FG – Firm Ground](https://mohamedarouhi13-cyber.github.io/777/FG.html) |
| Terrain humide ou boueux | [SG – Soft Ground](https://mohamedarouhi13-cyber.github.io/777/SG.html) |
| Pelouse artificielle | [AG – Artificial Ground](https://mohamedarouhi13-cyber.github.io/777/AG.html) |
| Terrain dur ou synthétique court | [TF – Turf](https://mohamedarouhi13-cyber.github.io/777/TF.html) |
| Salle et futsal | [IC – Indoor](https://mohamedarouhi13-cyber.github.io/777/IC.html) |

## Tester le panier

1. Dans la collection FG, cliquez sur **Acheter** pour ajouter une paire de Nike Mercurial Vapor FG à 1 900 DH.
2. Ajoutez une paire de Nike Mercurial Vapor IC à 950 DH depuis la collection IC.
3. Ouvrez le panier. Le total est de **2 850 DH**.
4. Choisissez la pointure 42 pour le modèle FG et passez sa quantité à 2. Le total passe à **4 750 DH**.

Le panier conserve les articles, les pointures (40 à 43) et les quantités dans le navigateur grâce à `localStorage`. Vous pouvez supprimer une ligne ou vider tout le panier.

> **Mode démo** — Le bouton **Valider** affiche un message de remerciement. Aucune commande n’est transmise au vendeur et aucun paiement n’est effectué.

## Lancer le projet en local

Le site utilise HTML, CSS, Bootstrap 5 et JavaScript. Il fonctionne sans étape de compilation. Avec Git et Python 3 installés, lancez les commandes suivantes dans un terminal.

```bash
git clone https://github.com/mohamedarouhi13-cyber/777.git
cd 777
python -m http.server 8000 --bind 127.0.0.1
```

Ouvrez [la boutique en local](http://127.0.0.1:8000/) dans votre navigateur. Une connexion Internet est nécessaire pour charger Bootstrap depuis le CDN.

## Auteur

[Mohamed Arouhi](https://mohamed-arouhi.mohamedarouhi13.workers.dev/) · [GitHub](https://github.com/mohamedarouhi13-cyber)
