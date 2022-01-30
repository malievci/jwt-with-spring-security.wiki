JWT is very secure way to transfer info from one party to anothor as a JSON object.

Three parts and each encoded Base64:

    HEADER
     `{`
     `alg: "HS256"`
     `typ: "JWT"`
     `}`

     PAYLOAD
     `{`
     `"sub": "mali72"`
     `"name": "mali evci"`
     `"iat": 1214244`
     `"claims": "create, edit"`
     `}`

     SIGNATURE
     `{`
     `256-bit signature`
     `}`