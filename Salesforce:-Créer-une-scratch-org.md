1.  Connexion à la Dev hub

> Dans vs code, utilisez l'option ctrl + maj + P et sélectionnez Authorize a DevHub

> Ou en utilisant la commande sfdx:
```
 sfdx force:auth:web:login -d -a mon-alias
```

>  Comment changer un alias d'une org:

```
 sfdx force:alias:set nouveau-nom=mon-adresse@mon-domaine.com 
```

> Comment changer de DevHub par default

```
 sfdx force:config:set defaultdevhubusername=me@myhub.org
```
> Vous pouvez vérifier dans la liste des org connectées en utilisant sfdx:
```
 sfdx force:org:list
```
> (U): org actuelle

> (D): org par default

2. Création du projet

> Grace à vscode et avec l'option ctrl + maj + P, créez un propret standard

> Ou en utilisant les commandes sfdx:

```
 mkdir my_sfdx_project
 cd my_sfdx_project
```

> Cloner le projet et mettez sur la bonne branche la plus stable:

```
 git clone https://github.com/trailheadapps/dreamhouse-lwc.git
```

3. Céez l'organisation scratch et attribuez-lui un alias 

```
 sfdx force:org:create -s -f config/project-scratch-def.json -a mon-alias
```

> Vous remarquerez qu’il n’y a pas de mot de passe. En effet, Salesforce DX utilise des jetons d’authentification en cache.

4. Ouvrez l’organisation test que vous venez de créer en exécutant la commande suivante :

```
 sfdx force:org:open
```

> L’organisation test étant définie comme votre organisation par défaut via l’indicateur -s, le système stocke le jeton d’authentification et s’en sert pour se connecter à votre place. L’indicateur -s vous évite de vous connecter manuellement et de mémoriser des mots de passe.

1. Poussez l'application:

```
 sfdx force:source:push -u MyGroovyScratchOrg
```
> La source de vérité est la branche master

# Supprimer une scratch org

```
sfdx force:org:delete -u PkgScratch
```
# Créer un mot de pass
```
sfdx force:user:password:generate --targetusername <username> 
```

# Modifier de scratch org
```
sfdx force:config:set defaultusername=test-xxxxxxxx@example.com
```

# Modifier de Dev hub par defaut
```
sfdx force:auth:web:login --setdefaultdevhubusername --setalias Devxx --instanceurl https://CSxx.salesforce.com
```