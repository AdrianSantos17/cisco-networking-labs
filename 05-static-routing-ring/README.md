# Practice 05 — Static Routing in a Router Ring

**Enrutamiento estático en topología de anillo**

Tres routers Cisco 1841 forman un anillo mediante enlaces seriales. Cada router conecta un switch y dos PCs. Hay seis rutas estáticas a las LAN remotas.

**Conceptos:** Enlaces seriales, redes /24, rutas estáticas, selección del siguiente salto.

- [Abrir archivo Packet Tracer](static-routing-ring.pkt) (descargar y abrir en la aplicación)
- Archivo original: `AMSC-practica5.pkt`
- Versión registrada: `8.2.2.0400`

## Topología lógica

```mermaid
flowchart LR
    N0["R1 (1841)"]
    N1["R2 (1841)"]
    N2["R3 (1841)"]
    N3["SW1 (2950-24)"]
    N4["PC1 (PC-PT)"]
    N5["PC2 (PC-PT)"]
    N6["SW2 (2950-24)"]
    N7["PC3 (PC-PT)"]
    N8["PC4 (PC-PT)"]
    N9["SW3 (2950-24)"]
    N10["PC5 (PC-PT)"]
    N11["PC6 (PC-PT)"]
    N3 ---|"Ethernet directo"| N0
    N3 ---|"Ethernet directo"| N4
    N3 ---|"Ethernet directo"| N5
    N6 ---|"Ethernet directo"| N1
    N6 ---|"Ethernet directo"| N7
    N6 ---|"Ethernet directo"| N8
    N9 ---|"Ethernet directo"| N2
    N9 ---|"Ethernet directo"| N10
    N9 ---|"Ethernet directo"| N11
    N0 ---|"Serial"| N1
    N1 ---|"Serial"| N2
    N2 ---|"Serial"| N0
```

Diagrama derivado de los enlaces guardados; no es una captura de la aplicación. No se muestra el dispositivo de distribución eléctrica.

## Inventario

| Nombre | Tipo | Modelo |
| --- | --- | --- |
| R1 | Router | 1841 |
| R2 | Router | 1841 |
| R3 | Router | 1841 |
| SW1 | Switch | 2950-24 |
| PC1 | Pc | PC-PT |
| PC2 | Pc | PC-PT |
| SW2 | Switch | 2950-24 |
| PC3 | Pc | PC-PT |
| PC4 | Pc | PC-PT |
| SW3 | Switch | 2950-24 |
| PC5 | Pc | PC-PT |
| PC6 | Pc | PC-PT |
| Power Distribution Device0 | Power Distribution Device | Power Distribution Device |

## Direccionamiento IPv4 guardado

| Dispositivo | Interfaz | IPv4 | Máscara | Gateway (PC) |
| --- | --- | --- | --- | --- |
| R1 | FastEthernet0/0 | 192.168.1.1 | 255.255.255.0 | — |
| R1 | Serial0/1/0 | 200.100.5.1 | 255.255.255.0 | — |
| R1 | Serial0/1/1 | 200.100.15.2 | 255.255.255.0 | — |
| R2 | FastEthernet0/0 | 192.168.2.1 | 255.255.255.0 | — |
| R2 | Serial0/1/0 | 200.100.10.1 | 255.255.255.0 | — |
| R2 | Serial0/1/1 | 200.100.5.2 | 255.255.255.0 | — |
| R3 | FastEthernet0/0 | 192.168.3.1 | 255.255.255.0 | — |
| R3 | Serial0/1/0 | 200.100.15.1 | 255.255.255.0 | — |
| R3 | Serial0/1/1 | 200.100.10.2 | 255.255.255.0 | — |
| PC1 | FastEthernet0 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| PC2 | FastEthernet0 | 192.168.1.12 | 255.255.255.0 | 192.168.1.1 |
| PC3 | FastEthernet0 | 192.168.2.11 | 255.255.255.0 | 192.168.2.1 |
| PC4 | FastEthernet0 | 192.168.2.12 | 255.255.255.0 | 192.168.2.1 |
| PC5 | FastEthernet0 | 192.168.3.11 | 255.255.255.0 | 192.168.3.1 |
| PC6 | FastEthernet0 | 192.168.3.12 | 255.255.255.0 | 192.168.3.1 |

## Enlaces guardados

| Origen | Puerto | Destino | Puerto | Tipo |
| --- | --- | --- | --- | --- |
| SW1 | FastEthernet0/24 | R1 | FastEthernet0/0 | Ethernet directo |
| SW1 | FastEthernet0/1 | PC1 | FastEthernet0 | Ethernet directo |
| SW1 | FastEthernet0/2 | PC2 | FastEthernet0 | Ethernet directo |
| SW2 | FastEthernet0/24 | R2 | FastEthernet0/0 | Ethernet directo |
| SW2 | FastEthernet0/1 | PC3 | FastEthernet0 | Ethernet directo |
| SW2 | FastEthernet0/2 | PC4 | FastEthernet0 | Ethernet directo |
| SW3 | FastEthernet0/24 | R3 | FastEthernet0/0 | Ethernet directo |
| SW3 | FastEthernet0/1 | PC5 | FastEthernet0 | Ethernet directo |
| SW3 | FastEthernet0/2 | PC6 | FastEthernet0 | Ethernet directo |
| R1 | Serial0/1/0 | R2 | Serial0/1/1 | Serial |
| R2 | Serial0/1/0 | R3 | Serial0/1/1 | Serial |
| R3 | Serial0/1/0 | R1 | Serial0/1/1 | Serial |

## Rutas estáticas

| Router | Destino | Máscara | Siguiente salto |
| --- | --- | --- | --- |
| R1 | 192.168.2.0 | 255.255.255.0 | 200.100.5.2 |
| R1 | 192.168.3.0 | 255.255.255.0 | 200.100.5.2 |
| R2 | 192.168.3.0 | 255.255.255.0 | 200.100.10.2 |
| R2 | 192.168.1.0 | 255.255.255.0 | 200.100.10.2 |
| R3 | 192.168.1.0 | 255.255.255.0 | 200.100.15.2 |
| R3 | 192.168.2.0 | 255.255.255.0 | 200.100.15.2 |

## Verificación sugerida

- [ ] En cada router ejecutar `show ip interface brief` y `show ip route`.
- [ ] Desde PC1, probar `ping 192.168.2.11` y `ping 192.168.3.11`.
- [ ] Desde PC3, probar `ping 192.168.1.11`; verificar saltos con `tracert 192.168.1.11`.
- [ ] Comprobar estado de enlaces seriales y reloj DCE; no asumir tolerancia a fallos por el anillo físico.

Estas pruebas son instrucciones para ejecutar en Packet Tracer; no fueron realizadas durante la preparación del repositorio. Los archivos binarios originales no se editaron.
