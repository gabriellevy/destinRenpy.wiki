Système plus élaboré de création d'événement que celui de base, avec un modificateur de proba : 

`

        probaAntrustion = proba.Proba(0.03, True)
        modifProbaAntrustion = modifProba.ModifProba(0.08, usurpationPlusQue4)
        probaAntrustion.ajouterModifProba(modifProbaAntrustion)
        antrustions = declencheur.Declencheur(probaAntrustion, "antrustions")
        antrustions.AjouterCondition(usurpationPlusQue2)
        selecteur_.ajouterDeclencheur(antrustions)

`

=> proba (relative) de 0.03 d'arriver si la condition 'usurpationPlusQue2' est remplie. Passe à proba de 0.11 d'arriver si la condition 'usurpationPlusQue4' est remplie.


[Échelle des probas des événements](Échelle-des-probas)