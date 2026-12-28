# Psychocriminologie : comprendre le passage à l’acte

**[Ouvrir le cours](https://thot586.github.io/comprendre-le-passage-a-l-acte/)**

Des repères sourcés pour prévenir, soigner et comprendre. 5 chapitres, 67 sources, 3 messages clés par chapitre.

État : contrôle scientifique fait le 25 décembre 2026, voir `docs/controle-scientifique.md`. Les pages de droit n'ont pas encore été relues par un juriste : elles le disent.

## Les messages clés

### 1. La loi et les chiffres donnent des repères

- La loi distingue contraventions, délits et crimes.
- Les chiffres de police ne comptent que les faits connus.
- Une enquête auprès des victimes éclaire une partie du reste.

### 2. Plusieurs facteurs se combinent dans un passage à l’acte

- Plusieurs facteurs se combinent, aucun ne suffit seul.
- Chaque théorie éclaire une partie de la question.
- Un facteur de risque n’est pas un destin.

### 3. Trouble psychique et violence, un lien limité

- La plupart des personnes avec un trouble psychique ne sont pas violentes.
- Alcool et drogues augmentent nettement le risque.
- Ces personnes sont aussi très exposées aux violences subies.

### 4. Évaluer le risque avec prudence et prévenir

- Un score aide à réfléchir, il ne prédit pas une personne.
- Les preuves des programmes sont inégales.
- Prévenir tôt et soutenir les victimes font partie du travail.

### 5. Les idées reçues résistent mal aux études

- Le portrait d’un auteur inconnu reste peu fiable.
- Les meurtres en série sont rares, même s’ils marquent.
- Aucun geste ne prouve un mensonge.

## Voir le cours

En ligne : https://thot586.github.io/comprendre-le-passage-a-l-acte/

Ou ouvrir `index.html` dans un navigateur. La page est seule : elle n'a pas besoin d'internet.

- « Écran suivant » avance dans la diapo. En bas, « Diapo suivante » ou « Voir le corrigé » indique ce qui va s’ouvrir. « Précédent » remonte, puis retrouve la fin de la diapo précédente.
- Au clavier, utilisez Espace, Entrée, → ou Page suivante pour avancer. Maj + Espace, ← ou Page précédente permettent de revenir.
- Pour présenter le cours, cochez « Mode projection » dans le plan. Les commandes changent alors directement de diapo. Ce choix dure jusqu’au rechargement.
- « Reprendre » retrouve le passage lu sur cet appareil si le navigateur accepte le stockage local. Les réponses aux questions restent dans la page.
- Faites défiler la page avec le doigt ou la molette.
- L'accueil tient sur un écran : la recherche, les chapitres, le glossaire, les sources et le bilan.
- Depuis la barre du haut, ouvrez le plan, le glossaire, les sources ou la recherche. Au téléphone, ouvrez le plan pour accéder au glossaire et aux sources. L’accueil n’a pas de retour. La recherche lit le cours, le glossaire et les sources.
- Un mot souligné montre son explication. « Fermer » ou Échap la referme.
- L'impression donne une version sur papier.

## Modifier le cours

Tout le contenu est dans `cours.json`. Python 3 suffit.

```bash
python3 outils/controle.py cours.json     # textes, sources et forme
python3 outils/construire.py              # refait index.html
node outils/presente.js index.html   # clavier, cas, quiz et impression, demande Playwright
node outils/regarde.js index.html /tmp/vues   # essai des écrans, de l'accueil, de la barre et de la recherche, demande Playwright
```

Le fichier `outils/lecture.js` provient de `fenohasina-socle/outils/diaporama/lecture.js`. Le générateur l’intègre pour la lecture hors ligne. Après synchronisation, reconstruire et tester aussi avec `node outils/lecture.cjs chemin/vers/index.html` depuis le socle.

## Auteur et licence

Dr FENOHASINA T.J. Felicien, psychiatre. Licence CC BY-NC-SA 4.0 pour le texte : voir `LICENCE.md`.
Les situations sont fictives. Ce cours informe. Il ne remplace ni un avis médical, ni un avis juridique.
