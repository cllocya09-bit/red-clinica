# Red empresarial para una clínica (IPv4 e IPv6)

Diseño y simulación en Cisco Packet Tracer de la red de una clínica privada con tres áreas: Administración, Recepción y Laboratorio.

Proyecto final del curso Redes 1, Ingeniería de Sistemas (UPN). Trabajo grupal de 5 integrantes.

![Topología de la red](topologia.png)

## Qué incluye

- 2 routers Cisco 2911, 3 switches 2960, 3 servidores y 18 PC.
- Direccionamiento dual-stack (IPv4 e IPv6).
- DHCPv4 y DHCPv6 stateful desde el router principal.
- Servicios DNS, HTTP y correo (SMTP/POP3).
- Enlace a un ISP simulado con ruta por defecto y NAT/PAT.
- Acceso remoto por SSH y configuración básica de seguridad.

## Direccionamiento

| Área | IPv4 | IPv6 | Puerta de enlace |
|---|---|---|---|
| Administración | 192.168.10.0/24 | 2001:DB8:10::/64 | 192.168.10.1 |
| Recepción | 192.168.20.0/24 | 2001:DB8:20::/64 | 192.168.20.1 |
| Laboratorio | 192.168.30.0/24 | 2001:DB8:30::/64 | 192.168.30.1 |

Enlace WAN: 203.0.113.0/30. Red externa simulada: 198.51.100.0/24.

## Cómo abrirlo

1. Instala Cisco Packet Tracer 9.0 o superior.
2. Abre `red-clinica.pkt`.
3. Espera a que los enlaces se activen y prueba con `ping` y `nslookup` desde cualquier PC.

## Limitaciones

Es una simulación: la salida a Internet no es real. Como mejoras quedan las VLAN por área, las listas de acceso y un segundo enlace al ISP.
