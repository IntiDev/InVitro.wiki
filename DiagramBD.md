# Estructura de la base de datos.

La base de datos elegida es no relacional y se divide en 3 colecciones principales:

### Usuarios

```json
const users = [
    {
        "userId": "MOORO25631EREW25",
        "UserData": {
            "lastName": "User",
            "name": "New",
            "numberContact": 555555,
            "email": "newuser@gmail.com",
            "rol": "Admin",
            "identityNumber": "MOORO25631EREW25",
            "userStatus": true,
            "documentType": "INE"
        }
    }
]
```

### Exámenes Clínicos

```json
const exams = [
    {
        "examId": "S4EJLmAfAy8-549ioAb2h",
        "exam": {
            "examId": "S4EJLmAfAy8-549ioAb2h",
            "consultId": "16-7-2020-1:45:59",
            "typeExam": "Sangre",
            "pdfURL": null,
            "status": false
        }
    }
]
```

### Historial Clínico

```json
const clinicHistory = [
    {
        "consultId": "16-7-2020-1:45:59",
        "consult": {
            "consultId": "16-7-2020-1:45:59",
            "indications": "Favor de acudir al área de exámenes clinico en ayunas de más de 6hrs",
            "aditionalData": "blabla",
            "date": "Thu Jul 16 2020"
        }
    }
]
```
