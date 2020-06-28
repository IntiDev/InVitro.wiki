# Estructura de la base de datos.

La base de datos elegida es no relacional y se divide en 3 colecciones principales:

### Usuarios

```json
const users = [
    {
      "userId": 52632563,
      "userInfo": 
                {
                    "documentType": "INE",
                    "email": "claudia-vasquez@correo.com",
                    "identityCard": 52632563,
                    "name": "Claudia",
                    "lastName": "Vasquez",
                    "numberContact": "31X XXX XX XX",
                    "rol": "Patient",
                    "userStatus": true,
                }
    }
]
```

### Exámenes Clínicos

```json
const exams = [
    {
      "examId": "grs25dfsT5622asfIOKd",
      "examData": 
                {
                    "dateCreate": "2020-06-28 17:00:00",
                    "idClinicHistory": "22asfIOKdgrs25dfsT56",
                    "userId": 52632563,
                    "pdfId": 1234,
                    "status": "Pending",
                    "typeExam":
                            {
                                "idTypeExam": 1,
                                "nameExam": "Blood"
                            }
                }
    }
]
```

### Historia Clínica

```json
const clinicHistory = [
    {
      "idClinicHistory": "22asfIOKdgrs25dfsT56",
      "clinicHistoryData": 
                {
                    "dateEntry": "2020-06-30 09:00:00",
                    "idClinicHistory": "22asfIOKdgrs25dfsT56",
                    "description": "Patient refers strong stomachache, 3 days evolution",
                    "examRef":
                            {
                                "idTypeExam": 1,
                                "name": "Blood"
                            }
                }
    }
]
```
