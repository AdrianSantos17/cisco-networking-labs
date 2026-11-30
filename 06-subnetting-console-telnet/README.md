# Practice 06 — IPv4 Subnetting & Device Administration

**Subneteo IPv4 y administración por consola y Telnet**

Un router Cisco 1841 interconecta dos subredes /28; un switch tiene una IP de administración en VLAN 1. PC1 dispone de un enlace de consola al router. Se observan contraseñas de laboratorio y configuración Telnet. La interfaz serial configurada no tiene enlace físico.

**Conceptos:** Subneteo /28, administración de switch, consola, contraseñas IOS y Telnet (protocolo sin cifrado, únicamente para laboratorio).

- [Abrir archivo Packet Tracer](subnetting-console-telnet.pkt) (descargar y abrir en la aplicación)
- Archivo original: `AMSC-practica6.pkt`
- Versión registrada: `8.2.2.0400`

## Topología lógica

```mermaid
flowchart LR
    N0["PC1 (PC-PT)"]
    N1["Router1 (1841)"]
    N2["Switch1 (2950-24)"]
    N3["PC2 (PC-PT)"]
    N4["PC3 (PC-PT)"]
    N1 ---|"Ethernet directo"| N2
    N2 ---|"Ethernet directo"| N3
    N2 ---|"Ethernet directo"| N4
    N0 ---|"Ethernet cruzado"| N1
    N0 ---|"Consola (rollover)"| N1
```

Diagrama derivado de los enlaces guardados; no es una captura de la aplicación. No se muestra el dispositivo de distribución eléctrica.

## Inventario

| Nombre | Tipo | Modelo |
| --- | --- | --- |
| PC1 | Pc | PC-PT |
| Router1 | Router | 1841 |
| Switch1 | Switch | 2950-24 |
| PC2 | Pc | PC-PT |
| PC3 | Pc | PC-PT |
| Power Distribution Device0 | Power Distribution Device | Power Distribution Device |

## Direccionamiento IPv4 guardado

| Dispositivo | Interfaz | IPv4 | Máscara | Gateway (PC) |
| --- | --- | --- | --- | --- |
| PC1 | FastEthernet0 | 198.133.219.1 | 255.255.255.240 | 198.133.219.14 |
| Router1 | FastEthernet0/0 | 198.133.219.14 | 255.255.255.240 | — |
| Router1 | FastEthernet0/1 | 198.133.219.30 | 255.255.255.240 | — |
| Router1 | Serial0/0/0 | 10.0.0.1 | 255.0.0.0 | — |
| Switch1 | Vlan1 | 198.133.219.19 | 255.255.255.240 | — |
| PC2 | FastEthernet0 | 198.133.219.17 | 255.255.255.240 | 198.133.219.30 |
| PC3 | FastEthernet0 | 198.133.219.18 | 255.255.255.240 | 198.133.219.30 |

## Enlaces guardados

| Origen | Puerto | Destino | Puerto | Tipo |
| --- | --- | --- | --- | --- |
| Router1 | FastEthernet0/1 | Switch1 | FastEthernet0/1 | Ethernet directo |
| Switch1 | FastEthernet0/2 | PC2 | FastEthernet0 | Ethernet directo |
| Switch1 | FastEthernet0/3 | PC3 | FastEthernet0 | Ethernet directo |
| PC1 | FastEthernet0 | Router1 | FastEthernet0/0 | Ethernet cruzado |
| PC1 | RS 232 | Router1 | Console | Consola (rollover) |

## Administración

| Dispositivo | Autenticación configurada | Telnet |
| --- | --- | --- |
| Router1 | Configurada | Configurado |
| Switch1 | Configurada | Configurado |

No se reproducen contraseñas ni hashes en esta documentación. No reutilizar estas credenciales.

Subredes conectadas por Ethernet: `198.133.219.0/28` (hosts .1–.14) y `198.133.219.16/28` (hosts .17–.30). Las direcciones se mantienen tal como están en el laboratorio; no deben interpretarse como autorización para utilizar redes públicas reales.

## Verificación sugerida

- [ ] Desde PC1, probar `ping 198.133.219.14` y `ping 198.133.219.17`.
- [ ] Desde PC2, probar `ping 198.133.219.19` y `ping 198.133.219.1`.
- [ ] Verificar la consola con Desktop > Terminal en PC1.
- [ ] Inspeccionar `show ip interface brief` y la configuración de líneas VTY. Probar Telnet únicamente en el simulador con credenciales de laboratorio.

Estas pruebas son instrucciones para ejecutar en Packet Tracer; no fueron realizadas durante la preparación del repositorio. Los archivos binarios originales no se editaron.
