# Precio de la luz ahora ⚡

Web sencilla que muestra el precio actual de la electricidad en España (tarifa regulada PVPC, 2.0TD, Península) y una gráfica con los precios hora a hora del día, con la hora más barata, la más cara, la media y la mejor hora que queda. Cuando Red Eléctrica los publica (hacia las 20:15), también muestra los precios de mañana.

## Cómo funciona

Es una página estática (`index.html`, sin dependencias ni servidor) que consulta al abrirse la API pública de datos abiertos de Red Eléctrica de España:

```
https://apidatos.ree.es/es/datos/mercados/precios-mercados-tiempo-real
```

De la respuesta toma la serie **PVPC** (en €/MWh) y la convierte a €/kWh. Los precios son el término de energía: incluyen energía, peajes y cargos, sin impuestos.

## Uso

Abre `index.html` en el navegador o visita la página publicada con GitHub Pages. La página se actualiza sola cada 5 minutos.

Hecha con ayuda de Chati, el agente personal de Highlander.
