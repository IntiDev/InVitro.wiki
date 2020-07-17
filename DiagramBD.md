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
const exam = [
    {
        "userId": "MOORO25631EREW25",
        "examsAssigned": [
            {
                "examId": "3QUf7iM5zwyhrX1ajsGIe",
                "exam": {
                    "consultId": "15-7-2020-23:45:9",
                    "examId": "3QUf7iM5zwyhrX1ajsGIe",
                    "typeExam": "Sangre",
                    "pdfURL": "https://firebasestorage.googleapis.com/v0/b/in-vitro-470ae.appspot.com/o/C66ZE-3Og4iRBAQbQIh60.pdf?alt=media",
                    "status": true
                }
            }
        ]
    }
]
```

### Historial Clínico

```json
const clinicHistory = [
    {
        "userId": "MOORO25631EREW25",
        "consults": [
            {
                "consultId": "15-7-2020-23:45:9",
                "consult": {
                    "consultId": "15-7-2020-23:45:9",
                    "examsId": [
                        "3QUf7iM5zwyhrX1ajsGIe",
                        "i-3hQfn2_8WpFKP63PLNE"
                    ],
                    "indications": "Favor de acudir al área de exámenes clinico en ayunas de más de 6hrs",
                    "aditionalData": "blabla",
                    "date": "Wed Jul 15 2020"
                }
            }
        ] 
    }
]
```
