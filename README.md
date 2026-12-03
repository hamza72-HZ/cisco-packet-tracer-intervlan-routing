# Implementación de VLANs y Router-on-a-Stick en Cisco Packet Tracer

Práctica de segmentación de red y enrutamiento entre VLANs (**Inter-VLAN Routing**) desarrollada en **Cisco Packet Tracer** (nivel CCNA). El laboratorio conecta múltiples equipos distribuidos en dos switches (`SW1` y `SW2`) pertenecientes a tres VLANs distintas mediante enlaces troncales (**802.1Q**) y un router configurado bajo el modelo **Router-on-a-Stick**.

![Topología de red](<img width="950" height="458" alt="image" src="https://github.com/user-attachments/assets/3097789f-1b4f-4ed4-bd7c-0de4591e8fcb" />
)

## 1. Tabla de Direccionamiento y VLANs

| VLAN | Nombre / Uso | Subred | Máscara | Gateway (R1 Subinterfaz) | Dispositivos (Hosts) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | Departamento 1 | `10.0.0.0/26` | `255.255.255.192` | `10.0.0.62` (`G0/0.10`) | PC1 (`.1`), PC2 (`.2`), PC7 (`.3`), PC6 (`.4`) |
| **VLAN 20** | Departamento 2 | `10.0.0.64/26` | `255.255.255.192` | `10.0.0.126` (`G0/0.20`) | PC5 (`.65`) |
| **VLAN 30** | Departamento 3 | `10.0.0.128/26` | `255.255.255.192` | `10.0.0.190` (`G0/0.30`) | PC3 (`.129`), PC4 (`.130`) |
| **VLAN 99** | Native VLAN | — | — | — | VLAN nativa sin uso para seguridad del trunk |

## 2. Configuraciones Aplicadas

1. **Puertos de Acceso (Switches SW1 y SW2):**
   * Creación de las VLANs `10`, `20`, `30` y una VLAN nativa sin uso (ej. `VLAN 99`) en ambos switches.
   * Asignación de los puertos conectados a los PCs en modo acceso (`switchport mode access`) dentro de su VLAN correspondiente (`F0/1-F0/2` en VLAN 10 y `F0/3-F0/4` en VLAN 30 para SW1; `F0/1` en VLAN 20 y `F0/2-F0/3` en VLAN 10 para SW2).

2. **Enlaces Troncales (802.1Q):**
   * Enlace entre **SW1 (`G0/1`) y SW2 (`G0/1`)** configurado como trunk (`switchport mode trunk`), permitiendo únicamente el tráfico de las VLANs necesarias (`10, 20, 30`) y estableciendo una VLAN nativa dedicada.
   * Enlace entre **SW2 (`G0/2`) y R1 (`G0/0`)** configurado en modo trunk para transportar el tráfico etiquetado hacia el router.

3. **Router-on-a-Stick (Router R1):**
   * Creación de subinterfaces virtuales sobre `GigabitEthernet0/0` (`G0/0.10`, `G0/0.20`, `G0/0.30`) con encapsulación `dot1Q` y asignación de la **última dirección IP utilizable** de cada subred `/26` como puerta de enlace.

## 3. Verificación
* Pruebas de conectividad (`ping`) exitosas tanto entre equipos de la **misma VLAN** en distintos switches como entre equipos de **diferentes VLANs** a través de R1.
