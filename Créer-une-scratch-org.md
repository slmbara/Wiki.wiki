1.  Créer un projet
> Grace à vscode et avec la commande ctrl + maj + P, créez un propret standard

2. Définissez l'organisation par défaut et attribuez-lui un alias 

```
sfdx force:org:create -s -f config/project-scratch-def.json -a mon-alias
```

> Vous remarquerez qu’il n’y a pas de mot de passe. En effet, Salesforce DX utilise des jetons d’authentification en cache.

3. Ouvrez l’organisation test que vous venez de créer en exécutant la commande suivante :

```
sfdx force:org:open
```

> L’organisation test étant définie comme votre organisation par défaut via l’indicateur -s, le système stocke le jeton d’authentification et s’en sert pour se connecter à votre place. L’indicateur -s vous évite de vous connecter manuellement et de mémoriser des mots de passe.


