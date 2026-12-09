# Reglas de Firebase para la Caja y los Planes

La web guarda los datos en Firestore. La **Caja** cuenta sola los cortes de las citas reservadas.
Para poder **apuntar propinas, gastos, cortes sin cita y "no vino"** necesita una colección nueva, `caja`.
Los **planes mensuales** (cuando los enciendas) usan otra colección, `subs`.

Firestore bloquea todo lo que no esté permitido en sus reglas, así que hay que añadir estas dos.

## Cómo hacerlo

1. Entra en <https://console.firebase.google.com> → proyecto **barberia-96d24**.
2. Menú **Firestore Database** → pestaña **Reglas**.
3. Busca cómo comprueban tus reglas actuales que eres el barbero (lo que protege `bookings`).
   Suele ser algo como `request.auth.token.email == 'tu-correo@...'`.
4. Pega estos bloques **dentro** de `match /databases/{database}/documents { ... }`,
   cambiando `CORREO_DEL_BARBERO` por tu correo (el mismo que ya usan tus reglas):

```
    // ---- Caja: solo el barbero ----
    match /caja/{id} {
      allow read, write: if request.auth != null
                         && request.auth.token.email == 'CORREO_DEL_BARBERO';
    }

    // ---- Planes mensuales ----
    match /subs/{id} {
      // el barbero ve y cambia todos
      allow read, write: if request.auth != null
                         && request.auth.token.email == 'CORREO_DEL_BARBERO';
      // cada cliente ve los suyos
      allow read: if request.auth != null && resource.data.uid == request.auth.uid;
      // un cliente solo puede PEDIR un plan para sí mismo (queda pendiente hasta que lo cobras)
      allow create: if request.auth != null
                    && request.resource.data.uid == request.auth.uid
                    && id == request.auth.uid + '_' + request.resource.data.month
                    && request.resource.data.status == 'pending';
    }
```

5. Pulsa **Publicar**.

Si tus reglas usan otra forma de reconocerte (por ejemplo un `uid` o una función `isAdmin()`),
usa esa misma condición en lugar de la línea del correo.

## Encender los planes (cuando subas el corte a 5 €)

En `index.html`, dentro de `CONFIG`:

```js
price:5,
oldPrices:[{until:'2027-01-31',price:3}],   // último día que el corte costó 3 €
plans:{
  enabled:true,
  list:[ {id:'p2',name:'Plan 2 cortes',cuts:2,price:8} ]
},
```

- `oldPrices` sirve para que la caja siga contando a 3 € los cortes de antes de la subida.
- Cómo funciona un plan: el cliente lo pide desde la web → te aparece en **Panel → Agenda → Planes por cobrar** →
  cuando te pague, pulsas **Cobrado** → sus primeras citas de ese mes salen como "Incluida en tu plan" y la caja
  cuenta el dinero del plan el día que lo cobras.
