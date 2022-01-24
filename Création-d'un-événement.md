Lister ici pas à pas les actions à effectuer pour créer un événement


[Échelle des probas des événements](Échelle-des-probas)

### Structure de base

#### fonction python
La fonction suivante peut être créée dans un fichier rpy quelconque et doit être appelée juste avant le lancement du jeu, par exemple depuis script.rpy.

`
    init -5 python:
        import random
        from abs import declencheur
        from abs import selecteur

        def AjouterEvt():
            global selecteur_
            # événement 1
            evt1= declencheur.Declencheur(proba.Proba(0.03, True), "labelEvt1")
            evt1.AjouterCondition(uneConditionDeEvt1)
            selecteur_.ajouterDeclencheur(evt1)
'

#### partie renpy
Ensuite dans le même fichier on peut écrire la partie purement renpy : 

`

    label gestionPillage:
        scene bg cours_merovingienne
        with dissolve
        $ nomSenateur = gaulois_.CreerPrenom(True)
        "Le sénateur gallo-romain [nomSenateur] vient à vous se plaindre humblement des pillages causés par vos guerriers et vous demande d'y mettre un terme."
         jump fin_cycle
'


### Ajouter un test de carac

cf [échelle des tests](Tests-de-carac#Échelle-des-difficultés-de-test)]

Exemple : 

`

    "Texte avant le choix"
    $ test = testDeCarac.TestDeCarac(trait.Constitution.NOM, 3, situation_)
    menu:
        "Texte d'action (facultatif). [test.affichage_]":
            jump resTest
    label resTest:
        $ reussi = test.TesterDifficulte(situation_)
        if reussi:
            "réussi"
            # appliquer les effets de réussite
            jump testFini
        else:
            "raté"
            # appliquer les effets d'échec
            jump testFini
    label testFini:
        "test fini"
'