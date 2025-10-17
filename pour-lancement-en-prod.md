lors de la mise en production il est possible que l'on n’utilise pas de fichier `.env`
alors Les variables devront être injectées par l’environnement (Docker/K8s/CI) ou autres

donc dans le fichier backend/app/core/config.py

nous avons actuellement cela:
```
model_config = SettingsConfigDict(
        env_file=".env", case_sensitive=False
    )
```

et il faudra le modifier telle manière:

```
model_config = SettingsConfigDict(
        case_sensitive=True
    )
```