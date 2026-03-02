# 🔐 Port Scanner + Banner Grabber en Python

## Descripción

Este proyecto es una herramienta básica de escaneo de puertos desarrollada en Python.

El script:

- Escanea puertos del 1 al 200
- Detecta cuáles están abiertos
- Intenta capturar el banner del servicio activo
- Valida que la IP ingresada sea válida
- Usa timeout de 2 segundos

---

## Tecnologías utilizadas

- Python 3
- socket
- ipaddress

---

## Funcionamiento

1. El usuario ingresa una dirección IP.
2. Se valida que la IP sea válida.
3. Se escanean los puertos del 1 al 200.
4. Si el puerto está abierto:
   - Se muestra en pantalla.
   - Se intenta capturar el banner del servicio.
5. Se muestra mensaje de finalización.
