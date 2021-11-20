Lister ici pas à pas les actions à effectuer pour créer un événement


[Échelle des probas des événements](Échelle-des-probas)


### Ajouter un test de carac

`"Texte avant le choix"`

    `$ test = testDeCarac.TestDeCarac(trait.Constitution.NOM, [échelle du test cf [échelle des tests](Tests-de-carac#Échelle-des-difficultés-de-test)], situation_)`

    `menu:`
        `"Texte d'action (facultatif). [test.affichage_]":`
            `jump resTest`

    `label resTest:`
        `$ reussi = test.TesterDifficulte(situation_)`
        `if reussi:`
            `"réussi"`
            `# appliquer les effets de réussite`
            `jump testFini`
        `else:`
            `"raté"`
            `# appliquer les effets d'échec`
            `jump testFini`

    `label testFini:`
        `"test fini"`