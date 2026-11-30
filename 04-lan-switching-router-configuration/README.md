# Practice 04 — LAN Switching & Basic Router Configuration

**Conmutación LAN y configuración básica de router**

Dos segmentos independientes: una LAN de seis PCs conectadas a un switch y tres PCs conectadas directamente a interfaces distintas del router. No existe enlace físico entre el switch y el router.

**Conceptos:** IPv4, máscaras /8, /16 y /24, Ethernet directo y cruzado, puertas de enlace.

- [Abrir archivo Packet Tracer](lan-switching-router-configuration.pkt) (descargar y abrir en la aplicación)
- Archivo original: `AMSC-practica4.pkt`
- Versión registrada: `8.2.2.0400`

## Topología lógica

```mermaid
flowchart LR
    N0["Switch0 (2960-24TT)"]
    N2["PC0 (PC-PT)"]
    N3["PC1 (PC-PT)"]
    N4["PC2 (PC-PT)"]
    N5["PC3 (PC-PT)"]
    N6["PC4 (PC-PT)"]
    N7["PC5 (PC-PT)"]
    N8["PC6 (PC-PT)"]
    N9["PC7 (PC-PT)"]
    N10["PC8 (PC-PT)"]
    N11["Router0 (Router-PT-Empty)"]
    N0 ---|"Ethernet directo"| N2
    N0 ---|"Ethernet directo"| N3
    N0 ---|"Ethernet directo"| N4
    N0 ---|"Ethernet directo"| N7
    N0 ---|"Ethernet directo"| N6
    N0 ---|"Ethernet directo"| N5
    N11 ---|"Ethernet cruzado"| N8
    N11 ---|"Ethernet cruzado"| N9
    N11 ---|"Ethernet cruzado"| N10
```

Diagrama derivado de los enlaces guardados; no es una captura de la aplicación. No se muestra el dispositivo de distribución eléctrica.

## Inventario

| Nombre | Tipo | Modelo |
| --- | --- | --- |
| Switch0 | Switch | 2960-24TT |
| Power Distribution Device0 | Power Distribution Device | Power Distribution Device |
| PC0 | Pc | PC-PT |
| PC1 | Pc | PC-PT |
| PC2 | Pc | PC-PT |
| PC3 | Pc | PC-PT |
| PC4 | Pc | PC-PT |
| PC5 | Pc | PC-PT |
| PC6 | Pc | PC-PT |
| PC7 | Pc | PC-PT |
| PC8 | Pc | PC-PT |
| Router0 | Router | Router-PT-Empty |

## Direccionamiento IPv4 guardado

| Dispositivo | Interfaz | IPv4 | Máscara | Gateway (PC) |
| --- | --- | --- | --- | --- |
| PC0 | FastEthernet0 | 192.168.10.1 | 255.255.255.0 | — |
| PC1 | FastEthernet0 | 192.168.10.2 | 255.255.255.0 | — |
| PC2 | FastEthernet0 | 192.168.10.3 | 255.255.255.0 | — |
| PC3 | FastEthernet0 | 192.168.10.6 | 255.255.255.0 | — |
| PC4 | FastEthernet0 | 192.168.10.5 | 255.255.255.0 | — |
| PC5 | FastEthernet0 | 192.168.10.4 | 255.255.255.0 | — |
| PC6 | FastEthernet0 | 10.10.10.10 | 255.0.0.0 | 10.10.10.1 |
| PC7 | FastEthernet0 | 172.16.10.10 | 255.255.0.0 | 172.16.10.1 |
| PC8 | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| Router0 | FastEthernet0/0 | 10.10.10.1 | 255.0.0.0 | — |
| Router0 | FastEthernet1/0 | 172.16.10.1 | 255.255.0.0 | — |
| Router0 | FastEthernet2/0 | 192.168.1.1 | 255.255.255.0 | — |

## Enlaces guardados

| Origen | Puerto | Destino | Puerto | Tipo |
| --- | --- | --- | --- | --- |
| Switch0 | FastEthernet0/1 | PC0 | FastEthernet0 | Ethernet directo |
| Switch0 | FastEthernet0/2 | PC1 | FastEthernet0 | Ethernet directo |
| Switch0 | FastEthernet0/3 | PC2 | FastEthernet0 | Ethernet directo |
| Switch0 | FastEthernet0/4 | PC5 | FastEthernet0 | Ethernet directo |
| Switch0 | FastEthernet0/5 | PC4 | FastEthernet0 | Ethernet directo |
| Switch0 | FastEthernet0/6 | PC3 | FastEthernet0 | Ethernet directo |
| Router0 | FastEthernet0/0 | PC6 | FastEthernet0 | Ethernet cruzado |
| Router0 | FastEthernet1/0 | PC7 | FastEthernet0 | Ethernet cruzado |
| Router0 | FastEthernet2/0 | PC8 | FastEthernet0 | Ethernet cruzado |

## Verificación sugerida

- [ ] Desde PC0, probar `ping 192.168.10.2` y otras PCs de su LAN.
- [ ] Desde PC6, probar `ping 172.16.10.10` y `ping 192.168.1.10`.
- [ ] Comprobar las interfaces del router con `show ip interface brief`.
- [ ] No esperar comunicación entre la LAN del switch y el router: son segmentos separados.

Estas pruebas son instrucciones para ejecutar en Packet Tracer; no fueron realizadas durante la preparación del repositorio. Los archivos binarios originales no se editaron.
