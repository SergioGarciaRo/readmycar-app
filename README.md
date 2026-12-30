<p align="center">
  <a href="https://readmycar.app/"><img src="share/og.png" width="720" alt="El panel de READMYCAR en un móvil, con el simulador / The READMYCAR panel on a phone, with the simulator"></a>
</p>

<h1 align="center">READMYCAR</h1>
<p align="center"><b>Lee lo que dice tu coche</b> · Read what your car says<br><br><a href="https://readmycar.app/"><b>Abrir la app / Open the app</b></a></p>

<p align="center">
  <img src="share/panel.png" width="230" alt="El panel, con el simulador / The panel, with the simulator">
  <img src="share/alert.png" width="230" alt="Un aviso, con el simulador / A notice, with the simulator">
  <img src="share/health.png" width="230" alt="Una avería explicada, con el simulador / A fault explained, with the simulator">
</p>

---

## Español

READMYCAR enseña en directo lo que mide tu coche, con un adaptador OBD Bluetooth: velocidad, revoluciones, temperaturas, consumo y batería. Lee las averías y explica sus códigos con palabras. Te avisa si algo se sale de lo normal y graba tus viajes.

Es gratis, no pide cuenta y **solo lee**: no borra averías ni cambia nada en el coche. ¿No tienes adaptador? Trae un simulador para ver cómo es.

### Qué hace falta

| | |
|---|---|
| **Android** | Chrome |
| **iPhone** | [Bluefy](https://apps.apple.com/app/id1492822055), un navegador gratuito que llega al Bluetooth. Safari no puede |
| **Ordenador** | Chrome o Edge, con Bluetooth |
| **Adaptador** | Compatible con ELM327 y **Bluetooth LE** (también llamado BLE o 4.0). Los de wifi y los de Bluetooth antiguo no sirven |
| **Coche** | Con toma OBD-II. En Europa, los de gasolina desde 2001 y los diésel desde 2004, aproximadamente. Cada uno da más o menos datos |

### Cómo está probada

- **4406 pruebas automáticas.** El programa que publica la app las pasa antes, y no publica si falla una. Otras 103 la usan tocando la pantalla, en vertical y en horizontal.
- **2 coches reales:** Mercedes-Benz C 220 d Coupé 2.0 d (OM654), 2019; Opel Astra H 1.9 CDTI, 2005. Se leyeron con un iPhone y un adaptador Vgate iCar Pro Bluetooth 4.0. En otros coches, con Android, con ordenador y con otros adaptadores debería ir lo que sea estándar, pero falta probarlo.
- **16 situaciones simuladas** y **10 fallos de conexión provocados**, desde una respuesta que no llega hasta un corte.

### Por dentro

Es una web instalable, hecha con TypeScript y Svelte, sin servidor propio. Todo lo que se envía al coche pasa por una sola función con una lista cerrada: de los 256 servicios de diagnóstico que caben en una petición solo admite 8, los de lectura, y nunca el que pide el número de bastidor. Los datos del coche se quedan en el aparato salvo que tú los compartas. Las visitas a la página se miden con Google Analytics solo si el visitante lo acepta, y la página no le deja al navegador conectar con nada más. Una vez abierta, funciona sin cobertura en los navegadores que pueden guardarla, como Chrome. Sabe leer 97 datos y explica 2625 códigos de avería.

### En preparación

Hay una versión posterior ya desarrollada que amplía la lectura con códigos propios de los fabricantes. Se publicará cuando termine la revisión de las licencias de sus fuentes y se disponga de los permisos necesarios.

### Licencia

Software propietario, todos los derechos reservados: ver [`LICENSE`](LICENSE) y [`AI-NOTICE.md`](AI-NOTICE.md). Aquí está la app compilada, versión 1.10.1; el código fuente no es público. Lo que es de otras personas conserva su licencia y está en [`THIRD-PARTY.md`](THIRD-PARTY.md).

Se ofrece tal cual, sin garantía. No sustituye al cuadro del coche, a un taller ni a la ITV. Las marcas que se nombran son de sus dueños y no tienen relación con READMYCAR.

---

## English

READMYCAR shows live what your car measures, with a Bluetooth OBD adapter: speed, engine speed, temperatures, consumption and battery. It reads the faults and explains their codes in words. It tells you if something is out of the ordinary, and records your trips.

It is free, asks for no account and **only reads**: it clears no faults and changes nothing in the car. No adapter? It has a simulator to see what it is like.

### What you need

| | |
|---|---|
| **Android** | Chrome |
| **iPhone** | [Bluefy](https://apps.apple.com/app/id1492822055), a free browser that can use Bluetooth. Safari cannot |
| **Computer** | Chrome or Edge, with Bluetooth |
| **Adapter** | Compatible with ELM327 and **Bluetooth LE** (also called BLE or 4.0). Wi-Fi adapters and those with older Bluetooth do not work |
| **Car** | With an OBD-II socket. In Europe, petrol cars from about 2001 and diesel ones from about 2004. Each one gives more or less data |

### How it is tested

- **4,406 automatic tests.** The program that publishes the app runs them first, and does not publish if one fails. Another 103 use it by tapping the screen, upright and on its side.
- **2 real cars:** Mercedes-Benz C 220 d Coupé 2.0 d (OM654), 2019; Opel Astra H 1.9 CDTI, 2005. They were read with an iPhone and a Vgate iCar Pro Bluetooth 4.0 adapter. In other cars, on Android, on a computer and with other adapters, what is standard should work, but it has yet to be tried.
- **16 simulated situations** and **10 link failures caused on purpose**, from an answer that does not arrive to a lost connection.

### Inside

It is an installable website made with TypeScript and Svelte, with no server of its own. Everything sent to the car goes through a single function with a closed list: of the 256 diagnostic services that fit in a request it takes only 8, those that read, and never the one that asks for the vehicle identification number. The data of the car stay on the device unless you share them. Visits to the page are measured with Google Analytics only if the visitor accepts, and the page lets the browser connect to nothing else. Once opened, it works without coverage in browsers that can keep it, such as Chrome. It can read 97 values and explains 2,625 trouble codes.

### In preparation

A later version has already been developed that extends the reading with codes specific to the manufacturers. It will be published once the review of the licences of its sources is complete and the necessary permissions are in place.

### Licence

Proprietary software, all rights reserved: see [`LICENSE`](LICENSE) and [`AI-NOTICE.md`](AI-NOTICE.md). This is the compiled app, version 1.10.1; its source code is not public. What belongs to other people keeps its licence and is in [`THIRD-PARTY.md`](THIRD-PARTY.md).

It is offered as it is, without warranty. It does not replace the dashboard of the car, a workshop or the periodic inspection. The makes named here belong to their owners and have no relation with READMYCAR.
