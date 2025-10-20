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

également dans backend/app/services/auth_service.py
ici
```
response.set_cookie(
        key="access_token",
        value=token,
        httponly=True,
        secure=False,  # True en prod (HTTPS)
        samesite="lax",  # adapter au besoin
        path="/",
        max_age=settings.ACCESS_TOKEN_EXPIRE_MINUTES * 60,
    )
```

modifier comme cela:
```
secure=True,
```

faire la meme modification ici: 
```
response.delete_cookie(
        key="access_token",
        httponly=True,
        secure=False,  # doit MATCH avec ce qui es mis dans set_auth_cookie
        samesite="lax",  # idem
        path="/",
    )
```

et en cas de besoin adapter en fonction du besoin (si Frontend et API sur des domaines différents mettre `"none"`) sinon laisser:
```
samesite="lax"
```