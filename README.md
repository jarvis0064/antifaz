# Antifaz

Sustitutos temporales para tus datos personales: das un proxy en lugar de tu dirección o tu DNI, funciona mientras hace falta y después caduca.

> **Estado:** idea en fase de viabilidad. Todavía no hay código ni se ha demostrado que sea posible. Este documento recoge hipótesis, no funcionalidades.

## El problema

Comprar unas zapatillas deja tu nombre, tu dirección y a menudo tu DNI en la base de datos de la tienda, en la del transportista, en varios correos y en una etiqueta pegada a una caja. Esos datos se quedan ahí durante años, se filtran, y no se pueden cambiar como se cambia una contraseña.

Para otros datos ya existe solución: los alias de correo ocultan tu email y las tarjetas virtuales ocultan tu tarjeta. Para la dirección postal y el documento de identidad no hay un equivalente de uso general.

## La idea

Un **proxy** es un valor que ocupa el lugar del dato real y cumple cuatro propiedades:

- **Verosímil:** tiene la forma del dato que sustituye, así que cabe en los mismos formularios.
- **Temporal:** tiene un periodo de validez, tras el cual deja de resolver al dato real.
- **Fungible:** los proxies son intercambiables entre sí. Ninguno dice nada de quién hay detrás, y uno caducado puede volver a asignarse.
- **Resoluble:** solo quien lo necesita de verdad, como el transportista que entrega el paquete, puede llegar al dato real, y solo durante la validez.

```mermaid
flowchart LR
    U[Persona] -- pide un proxy --> A[Antifaz]
    A -- proxy temporal --> U
    U -- rellena el formulario --> W[Sitio web]
    W -- proxy en BD, email, PDF, etiqueta --> T[Tercero autorizado]
    T -- resuelve durante la validez --> A
    A -- dato real --> T
```

El sitio web no participa ni sabe que existe Antifaz. Esa es la condición que hace útil el proyecto y también la que lo hace difícil.

## Objetivos

1. Que el usuario pueda completar un trámite corriente en la mayoría de sitios web sin entregar su dirección ni su DNI reales.
2. Que funcione sin integración ni colaboración del sitio web.
3. Que el proxy siga sirviendo cuando sale de la web: base de datos, email, PDF, papel, teléfono.
4. Que una filtración del sitio web no exponga el dato real, ni permita vincular a la misma persona entre sitios.
5. Que el propio Antifaz conozca lo mínimo posible y no se convierta en un punto único de filtración.

### Fuera de alcance

- Trámites que exigen identificación real por ley: banca, administración, contratos, registro de viajeros y similares.
- Suplantar a otra persona, eludir controles de edad o de fraude, o fabricar documentos de identidad.
- Anonimato frente a una autoridad judicial.

## Principales retos

### 1. Superar la validación de los formularios

Los campos comprueban longitud, caracteres, dígitos de control y, a veces, existencia. Cada dato plantea un problema distinto:

| Dato | Qué se suele validar | Dificultad |
|---|---|---|
| DNI | 8 dígitos y una letra de control (resto de dividir entre 23) | Cumplir el formato es trivial. Hacerlo sin usar el número de otra persona, no |
| NIE | X, Y o Z, 7 dígitos y letra de control | La misma que el DNI |
| Dirección | Código postal, provincia, autocompletado, a veces geocodificación | Tiene que existir y, además, tiene que poder recibir un paquete |

### 2. El DNI no tiene espacio libre conocido

Un número con letra correcta puede pertenecer a alguien. Generarlo al azar podría atribuir compras, deudas o incidencias a un tercero real. Hace falta encontrar un rango que se sepa no asignado, un identificador alternativo que los formularios acepten, o concluir que el DNI no es enmascarable así. **Es el mayor riesgo del proyecto.**

### 3. Una dirección tiene que funcionar en el mundo físico

Un email falso se redirige con software; un paquete, no. Alguien tiene que resolver el proxy y mover la caja. Las opciones van desde un punto de recogida o un reexpedidor, con un código en la línea de dirección, hasta un acuerdo con el transportista. Todas tienen coste, y las primeras dependen de que la tienda no rechace ese tipo de direcciones.

### 4. Sobrevivir a cualquier soporte

El proxy se va a imprimir, escanear, dictar por teléfono, copiar a mano, truncar, pasar a mayúsculas y perder las tildes. No puede depender de metadatos, enlaces ni caracteres especiales: **toda la información necesaria debe estar en el propio texto visible**, ser corta y, si es posible, detectar errores de transcripción.

### 5. Caducar cuando el papel no caduca

Una etiqueta impresa o una factura archivada sobreviven al proxy. Esto choca con la fungibilidad: si un proxy se reasigna, un documento antiguo podría apuntar a la persona equivocada. Hay que decidir cuánto dura la validez, cuánta cuarentena hay antes de reutilizar, y si se resuelve por proxy o por la pareja proxy y fecha. También qué pasa con devoluciones, garantías y envíos retrasados.

### 6. Decidir quién puede resolver

Si resolver es fácil, el proxy no protege. Si es difícil, el repartidor no entrega. Hay que autorizar a terceros que no conocen el sistema, limitar lo que ve cada uno y dejar rastro de cada consulta.

### 7. No crear un problema peor

La tabla que relaciona proxies con personas es un objetivo más valioso que cualquiera de las bases de datos que evita. Hay que estudiar cifrado en cliente, separación de conocimiento entre partes y borrado real al caducar.

### 8. Marco legal

Hay que aclarar, con asesoramiento profesional, al menos: dónde acaba el seudónimo y empieza la falsedad o la usurpación de identidad, qué implica dar un DNI que no es el propio en una compra, qué datos son obligatorios en una factura, qué dicen los términos de uso de los sitios, y qué obligaciones de RGPD asume quien opera el servicio.

## Milestone 1: identificar viabilidad

**Pregunta:** ¿existe al menos un tipo de dato y un caso de uso en el que un proxy temporal funcione de principio a fin, de forma legal y sin colaboración del sitio web?

El resultado es una decisión documentada, no un producto. Dirección y DNI se evalúan por separado, porque es probable que tengan respuestas distintas.

### Trabajo

- [ ] **Estado del arte.** Alias de correo, tarjetas virtuales, apartados y puntos de recogida, reexpedidores, direcciones digitales, y la cartera de identidad digital europea (EUDI Wallet) con su divulgación selectiva.
- [ ] **Muestra de sitios.** Elegir unos 30 sitios de sectores distintos y anotar qué datos piden, cuáles son obligatorios, cómo los validan y para qué los usan.
- [ ] **Análisis legal.** Resolver las preguntas del reto 8 antes de enviar ningún proxy de DNI a un sitio de terceros.
- [ ] **Espacio de proxies de DNI.** Determinar si hay valores que superen la validación y que con seguridad no pertenezcan a nadie.
- [ ] **Formato de proxy de dirección.** Proponer candidatos y probarlos contra las validaciones observadas.
- [ ] **Prueba de soportes.** Pasar los candidatos por impresión, escaneo con OCR, dictado, copia a mano y truncado, y medir cuántos se recuperan.
- [ ] **Prueba física.** Completar envíos reales a una dirección proxy, con consentimiento de todos los implicados, incluyendo una devolución y una entrega posterior a la caducidad.
- [ ] **Modelo de amenazas.** Qué aprende cada parte y qué ocurre si Antifaz se ve comprometido.

### Criterios de decisión

Umbrales iniciales, a revisar al terminar la muestra de sitios:

| Criterio | Seguir si |
|---|---|
| Aceptación | Al menos el 70 % de los sitios de la muestra acepta el proxy |
| Soportes | Al menos el 95 % de los proxies se recupera tras imprimir y escanear |
| Entrega | Los envíos de prueba llegan sin que la tienda conozca la dirección real |
| Terceros | Ningún proxy puede corresponder a una persona ajena |
| Legalidad | Sin impedimentos para el caso de uso elegido, según criterio profesional |

Terceros y legalidad son eliminatorios: si uno falla para un tipo de dato, ese dato se descarta aunque el resto se cumpla.

### Posibles resultados

- **Viable:** se define el milestone 2 con el caso de uso que mejor haya funcionado.
- **Viable en parte:** se reduce el alcance, por ejemplo solo a direcciones.
- **No viable:** se publica el porqué y se cierra el proyecto.

## Licencia

[MIT](LICENSE)
