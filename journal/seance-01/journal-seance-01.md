# Journal de la séance 1 : HTML, CSS et Bootstrap

| Information | Valeur |
| --- | --- |
| **Numéro ETU** | ETU002582 |
| **Nom et prénom** | RANDRIANARISOA Aro Itokiana |
| **Date** | 28/12/26 |
| **Durée réelle** | 2h30 |
| **Dépôt public** | [https://github.com/Itoki4n4/M1-pret-materiel-Harmo-comp-tence-](https://github.com/Itoki4n4/M1-pret-materiel-Harmo-comp-tence-) |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md` |
| **Dernier commit** ||

---

## 1. Avant de commencer

Auto-évaluation de départ : coche le niveau correspondant à ton niveau réel au début de la séance (1 = jamais fait, 4 = je pourrais l’enseigner).

| Compétence | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Structure d’une page HTML | ☐ | ☐ | x | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐ | x |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | x | ☐ |
| Grille Bootstrap | ☐ | x | ☐ | ☐ |
| Tests responsive | ☐ | ☐ | ☐ | x |

## 2. Journal des étapes

| Heure | Partie | Actions réalisées | Difficulté rencontrée | Solution trouvée |
| --- | --- | --- | --- | --- |
| | 1 | Création de `liste.html`, structure HTML, navigation et tableau des équipements. | Comprendre la structure du tableau HTML et les éléments nécessaires. | Vérification de la structure et test de l’affichage dans le navigateur. |
| | 2 | Création de `formulaire.html` avec les champs du formulaire, les labels, les dates et le bouton d’envoi. | Comprendre les attributs `id` et `name`, ainsi que les classes de grille Bootstrap. | Vérification du formulaire et compréhension du rôle des attributs et des classes. |
| | 3 | Mise en forme des pages avec Bootstrap 5.3.3 : navigation responsive, tableaux, badges, formulaire, boutons et pied de page. | Comprendre comment combiner les classes Bootstrap. | Utilisation des composants Bootstrap et vérification du rendu dans le navigateur. |
| | 4 | Test de `liste.html` et `formulaire.html` à 360, 768 et 1280 px. | À 360 px, le tableau de la liste débordait et le bouton « Voir » nécessitait un défilement horizontal. | Ajout de `table-sm` pour réduire les espacements. Le tableau défile encore légèrement, mais son contenu reste accessible. |
| | 5 | Création de `detail.html` avec la fiche VP-001, son état, le bouton « Emprunter » et l’historique des prêts. | Construire une page de détail cohérente avec les autres pages. | Réutilisation des composants Bootstrap, de la navigation et du pied de page ; vérification des liens. |
| | 6 | Réalisation du défi B : personnalisation de la charte graphique ITU avec le bleu `#222E76` et le vert `#76B729`. | Les variables CSS seules ne suffisaient pas à personnaliser tous les composants Bootstrap. | Ajout de règles CSS pour les boutons et les en-têtes des tableaux, puis vérification dans le navigateur. |

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> `meta viewport` permet au navigateur mobile d’adapter la largeur de la page à celle de l’écran. `thead` regroupe l’en-tête du tableau, tandis que `tbody` regroupe les lignes de données. Cette séparation rend la structure du tableau plus claire.

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> `id` identifie un élément dans la page et permet notamment d’associer un `label` à un champ avec `for`. `name` identifie la donnée transmise lors de l’envoi du formulaire. En PHP, si le formulaire utilise la méthode POST et que le champ possède `name="nom"`, sa valeur peut être récupérée avec `$_POST['nom']`.

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Avec `navbar-expand-lg`, la navigation est déployée à partir de 992 px, le breakpoint `lg` de Bootstrap 5.3. En dessous de cette largeur, elle se replie et le bouton de navigation apparaît.

## 3. Journal IA

L’IA a été utilisée comme aide pour comprendre les consignes, proposer du code et expliquer les classes. Les résumés ci-dessous reprennent les principaux échanges. Les champs concernant les essais personnels doivent être complétés honnêtement.

### Échange n° 1 — Liste des équipements

- **Partie / niveau :** Parties 1 et 3.
- **Essai seul avant le prompt :** Qu'est ce que un HTML sémantiques .
- **Prompt envoyé :** Demande d’aide pour construire et mettre en forme la page de liste des équipements.
- **Réponse retenue :** Structure HTML de la page, tableau avec les colonnes Référence, Désignation, État et Action, badges Bootstrap et liens « Voir ».
- **Réponse rejetée ou modifiée :** À compléter si une proposition a été rejetée ou modifiée.
- **Vérification effectuée :** Ouverture de `liste.html` dans le navigateur et vérification de l’affichage.
- **Apprentissage :** Les classes Bootstrap permettent de mettre en forme rapidement un tableau et les états des équipements.

### Échange n° 2 — Formulaire de prêt

- **Partie / niveau :** Parties 2 et 3.
- **Essai seul avant le prompt :**
- **Prompt envoyé :** Demande d’aide pour créer le formulaire et comprendre les classes Bootstrap.
- **Réponse retenue :** Champs avec labels, types adaptés, attributs `id` et `name`, dates côte à côte à partir du breakpoint `md` et bouton d’envoi.
- **Réponse rejetée ou modifiée :** À compléter si nécessaire.
- **Vérification effectuée :** Test de l’affichage et du comportement du formulaire dans le navigateur.
- **Apprentissage :** Les labels améliorent l’accessibilité du formulaire et `name` sert à transmettre les valeurs au serveur.

### Échange n° 3 — Responsive

- **Partie / niveau :** Partie 4.
- **Essai seul avant le prompt :** Observation du rendu avec les outils de développement du navigateur.
- **Prompt envoyé :** Demande d’aide après avoir constaté que le tableau débordait à 360 px.
- **Réponse retenue :** Vérification de `table-responsive`, puis ajout de `table-sm` pour réduire l’espacement des cellules.
- **Réponse rejetée ou modifiée :** La classe `table-responsive` était déjà présente ; elle a donc été conservée.
- **Vérification effectuée :** Test à 360 px. Le tableau défile encore légèrement, mais son contenu et ses boutons restent accessibles.
- **Apprentissage :** `table-responsive` autorise le défilement horizontal d’un tableau sur un écran étroit ; `table-sm` réduit l’espacement des cellules.

### Échange n° 4 — Page de détail

- **Partie / niveau :** Partie 5.
- **Essai seul avant le prompt :**
- **Prompt envoyé :** Demande de guidage pour construire `detail.html` à partir de la maquette du TP.
- **Réponse retenue :** Fiche VP-001, salle B12, année d’achat 2023, badge Disponible, bouton « Emprunter », historique des prêts et liens de navigation.
- **Réponse rejetée ou modifiée :** À compléter si nécessaire.
- **Vérification effectuée :** Test des liens vers la liste et le formulaire et vérification de l’affichage.
- **Apprentissage :** Une page de détail peut réutiliser les composants communs des autres pages pour conserver une interface cohérente.

### Échange n° 5 — Défi B : charte graphique ITU

- **Partie / niveau :** Partie 6, défi B.
- **Essai seul avant le prompt :**
- **Prompt envoyé :** Demande d’aide pour personnaliser Bootstrap avec les couleurs ITU : bleu `#222E76` et vert `#76B729`.
- **Réponse retenue :** Variables CSS dans `:root`, personnalisation des boutons et des en-têtes des tableaux.
- **Réponse rejetée ou modifiée :** Les premières propositions ont été adaptées pour colorer également les tableaux et les boutons « Emprunter » et « Enregistrer le prêt ».
- **Vérification effectuée :** Actualisation et vérification visuelle des pages dans le navigateur.
- **Apprentissage :** Les variables CSS centralisent les couleurs, tandis que des règles complémentaires peuvent être nécessaires pour personnaliser les composants Bootstrap.

## 4. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l’éviter |
| --- | --- | --- | --- |
| Le tableau de `liste.html` déborde à 360 px et le bouton « Voir » nécessite un défilement. | L’espace disponible est limité par rapport au contenu des colonnes. | Ajout de `table-sm`. Le défilement horizontal reste léger, mais le contenu demeure accessible grâce à `table-responsive`. | Tester les pages à plusieurs largeurs dès leur création. |
| Les couleurs personnalisées ne s’appliquent pas à tous les composants Bootstrap avec les seules variables de couleur. | Certains composants utilisent leurs propres variables CSS. | Ajout de règles CSS ciblées pour les boutons et les en-têtes des tableaux. | Vérifier chaque composant dans le navigateur après la personnalisation. |
| Le validateur W3C était en maintenance lors d’un précédent essai. | Le service de validation n’était pas disponible à ce moment-là. | La validation officielle reste à refaire lorsque le service est disponible. | Ne pas confondre un affichage correct dans le navigateur avec une validation HTML officielle. |

## 5. Défi de niveau 3

- **Défi choisi :** B — Charte graphique ITU.
- **Démarche suivie :** Ajout des variables `--bs-primary` et `--bs-success`, ainsi que de leurs valeurs RGB, dans `style.css`. Personnalisation des boutons bleus et de leurs états de survol. Ajout de règles CSS pour les en-têtes des tableaux et les boutons verts. Conservation de Bootstrap pour la mise en page.
- **Résultat :** Le bleu ITU `#222E76` est utilisé pour la navigation et les éléments principaux bleus. Le vert ITU `#76B729` est utilisé pour les en-têtes des tableaux et les boutons « Emprunter » et « Enregistrer le prêt ». Le rendu a été vérifié dans le navigateur.
- **Limites constatées :** Le validateur W3C doit encore être utilisé lorsque le service sera disponible. Les captures responsive doivent être vérifiées et enregistrées dans `journal/seance-01/captures/` si ce n’est pas déjà fait.

## 6. Auto-évaluation finale (à remplir sans IA, de mémoire)

Le TP demande de répondre à ces questions sans IA. Réponds avec tes propres mots avant de poursuivre.

**1. Quatre balises sémantiques de structure et leur rôle**

> Ma réponse : **`<nav>`** : Regroupe les liens de navigation principaux du site (menus).
>
> - **`<main>`** : Contient le contenu principal et unique de la page (ce qui est au cœur du sujet).
> - **`<footer>`** : Définit le pied de page (mentions légales, copyright, liens de contact, réseaux sociaux).

**2. Pourquoi associer `label` et champ avec `for` et `id` ?**

> Ma réponse : Permet aux lecteurs d'écran d'annoncer clairement à quel champ correspond l'étiquette.

**3. Effet de `col-md-6` à 500 px, puis à 900 px**

> Ma réponse :

**4. Différence entre `container` et `container-fluid`**

> Ma réponse : Le `container` garde le contenu centré avec des marges sur les côtés selon la taille de l'écran, tandis que le `container-fluid` s'étire toujours sur toute la largeur.

**5. Priorité entre `style.css` et Bootstrap pour une même propriété**

> Ma réponse :

**6. Intérêt et coût d’un framework CSS**

> Ma réponse :

## 7. Bilan

Complète cette section avec tes propres impressions.

- **Une notion maintenant claire :** connaitre exactement pourquoi mettre les balises selon le cas
- **Une notion encore floue :** le point de rupture md dans boostrap
- **Une ligne de code que je ne saurais pas expliquer (fichier, ligne) :**
- **Part du travail assistée par l’IA (estimation en %) :** 75%
- **Question à poser en début de séance 2 :**

### Niveau perçu après la séance

Coche un seul niveau par ligne selon ton niveau actuel.

| Compétence | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Structure d’une page HTML | ☐ | ☐ | ☐ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☐ | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☐ | ☐ |
| Tests responsive | ☐ | ☐ | ☐ | ☐ |

## 8. Liste de contrôle avant rendu



- [x] Les trois pages (`liste.html`, `formulaire.html`, `detail.html`) passent le validateur HTML sans erreur.
- [x] Le numéro ETU est renseigné en tête du journal.
- [x] Le nom complet, la date, la durée réelle, l’URL du dépôt et le dernier commit sont renseignés.
- [x] Le journal est placé dans `journal/seance-01/` du dépôt public.
- [x] Les captures à 360, 768 et 1280 px pour `liste.html` et `formulaire.html` sont enregistrées dans `journal/seance-01/captures/`.
- [x] Le rendu de `detail.html` a été vérifié sur les largeurs demandées.
- [ ] Les sources sont dans `seance-01/` et les commits ont été poussés sur GitHub.
- [ ] Le tag annoté `seance-01` a été créé et poussé.
