# Auth-Service Dokumentation

**Auth-service** håndtere authentication af vores brugere i vores auktionshus. Man kan tilgå servicen igennem Nginx-servicen som ruter den igennem port 4000: `localhost:4000/auth/`

## API Endpoints

### [POST] /Authservice/[login](https://github.com/GitPushers-Auktionshus/Auth-Service/blob/106f9af8ec8d0b4fd0a74759c4fb65a12ba93ed2/AuthServiceAPI/Controllers/AuthServiceController.cs#LL89C4-L89C4)

Tjekker om loginoplysning er korrekte. Returnerer en JWT-token genereret med brugerens brugernavn, hvis de er korrekte, og en unauthorized besked hvis ikke

Modtager et JSON-dokument med denne format:
```
{
	"Username": "string",
	"Password": "string",
}
```


### [GET] /AuthTest/[verify](https://github.com/GitPushers-Auktionshus/Auth-Service/blob/106f9af8ec8d0b4fd0a74759c4fb65a12ba93ed2/AuthServiceAPI/Controllers/AuthTestController.cs#LL20C8-L20C8)

Kan bruges til at teste, om den JWT-token, som man har modtaget, er authorized i vores projekt. Returnere authorized, hvis den er, og unauthorized hvis ikke. 

Ved test til JWT-token registreres under "Bearer Token"

