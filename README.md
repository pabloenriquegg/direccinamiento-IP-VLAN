# Direccionamiento IP y VLAN en una LAN

Trabajo colaborativo de la asignatura **Redes de Computadores** (curso 2023-2024).  
El objetivo fue recrear una topología de red en **GNS3**, configurar direccionamiento IPv4, asignar VLANs en switches y comprobar la conectividad con **Wireshark**.

## Integrantes
- Diego Domínguez  
- Pablo Enrique Guntín  
- Mario Valín López  

## Objetivos del proyecto
- Configurar una topología de red en GNS3 con routers, switches y hosts.  
- Asignar direcciones IPv4 y rutas por defecto a todos los dispositivos.  
- Configurar VLANs en switches con puertos en modo acceso y troncal.  
- Simular la comunicación entre hosts de la misma VLAN y de VLANs diferentes.  
- Capturar tráfico con Wireshark y analizar la comunicación entre hosts.  
- Documentar el proceso, incidencias y conclusiones en un informe colaborativo.  

## Estructura del repositorio
direccinamiento-IP-VLAN/
│── README.md
│── docs/
│ ├── direccionamiento-IP-VLAN.pdf
│── capturas/
│ ├── r1-to-r2.pcapng
│ ├── r2-to-r3.pcapng
│ └── sw1-to-sw2.pcapng
│── .gitignore


## Herramientas utilizadas
- **GNS3**: simulación de la topología de red.  
- **Wireshark**: análisis de tráfico entre dispositivos.  
- **Google Meet / WhatsApp**: coordinación del trabajo en grupo.  

## Resultados principales
- Configuración de routers y switches con direccionamiento y VLANs.  
- Asignación de direcciones IPv4 y verificación de rutas.  
- Comprobación de la conectividad mediante ping y capturas de tráfico.  
- Capturas de Wireshark documentadas en los informes PDF.  

## Conclusiones
El proyecto permitió reforzar los conocimientos de direccionamiento IP, configuración de VLANs y simulación de redes en GNS3. Además, sirvió como práctica de trabajo en equipo en un entorno técnico, resolviendo problemas de configuración y validando la conectividad de la red mediante pruebas reales.
