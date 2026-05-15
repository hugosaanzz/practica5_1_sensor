# Práctica 5.1 – Escáner I2C con ESP32

## 📖 Descripción general

En esta práctica se ha implementado un escáner I2C utilizando una placa ESP32 programada con PlatformIO y el framework Arduino.

El objetivo principal es detectar automáticamente dispositivos conectados al bus I2C y mostrar por el monitor serie la dirección hexadecimal de cada dispositivo encontrado.

Este tipo de programa es muy útil cuando se trabaja con sensores, pantallas OLED, módulos RTC, expansores de puertos u otros periféricos I2C, ya que permite comprobar si el cableado es correcto y conocer la dirección del dispositivo antes de utilizarlo en otros proyectos.

---

# 🎯 Objetivos de la práctica

- Comprender el funcionamiento básico del bus I2C.
- Inicializar la comunicación I2C en la ESP32.
- Escanear todas las direcciones posibles del bus.
- Detectar dispositivos conectados.
- Mostrar las direcciones I2C por el monitor serie.
- Comprobar el cableado de módulos I2C.

---

# 🧠 ¿Qué es I2C?

I2C es un bus de comunicación serie síncrono que permite conectar varios dispositivos usando solo dos líneas principales:

- SDA: línea de datos.
- SCL: línea de reloj.

En este bus existe normalmente:
- un maestro, en este caso la ESP32,
- y uno o varios esclavos, como sensores o pantallas.

Cada dispositivo I2C tiene una dirección propia, que permite al maestro identificarlo y comunicarse con él.

---

# 🤔 ¿Por qué se usa I2C?

Se utiliza I2C porque permite conectar varios módulos usando muy pocos pines del microcontrolador.

Sus ventajas principales son:
- solo necesita dos cables de comunicación,
- permite varios dispositivos en el mismo bus,
- es muy común en sensores y pantallas,
- facilita el montaje de proyectos IoT,
- y reduce el cableado necesario.

---

# 🔌 Pines I2C en ESP32

En la ESP32, los pines I2C más habituales son:

| Señal | Pin ESP32 |
|---|---|
| SDA | GPIO21 |
| SCL | GPIO22 |
| VCC | 3V3 |
| GND | GND |

En este código se utiliza:

```cpp
Wire.begin();
```

Al no indicar pines manualmente, la ESP32 usa los pines I2C por defecto del framework Arduino:
- SDA → GPIO21
- SCL → GPIO22

---

# 🔌 Materiales utilizados

| Componente | Función |
|---|---|
| ESP32 DevKit V1 | Microcontrolador principal |
| Módulo I2C | Dispositivo a detectar |
| Cable USB | Alimentación y programación |
| Cables jumper | Conexiones |
| Protoboard | Montaje del circuito |

Ejemplos de módulos I2C:
- pantalla OLED SSD1306,
- sensor AHT10,
- sensor BME280,
- módulo RTC DS3231,
- expansor PCF8574.

---

# 🔗 Conexiones físicas

## Conexión general de un dispositivo I2C

| Módulo I2C | ESP32 |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SDA | GPIO21 |
| SCL | GPIO22 |

---

# ⚙️ Funcionamiento del código

---

## 1. Inclusión de librerías

```cpp
#include <Arduino.h>
#include <Wire.h>
```

- `Arduino.h` permite usar las funciones básicas del framework Arduino.
- `Wire.h` permite utilizar la comunicación I2C.

---

## 2. Inicialización del bus I2C

```cpp
Wire.begin();
```

Esta instrucción inicia el bus I2C usando los pines por defecto de la ESP32.

---

## 3. Inicialización del monitor serie

```cpp
Serial.begin(115200);
```

El monitor serie se utiliza para mostrar los resultados del escaneo.

---

## 4. Mensaje inicial

```cpp
Serial.println("\nI2C Scanner");
```

Indica que el programa ha comenzado.

---

# 🔍 Proceso de escaneo

El programa recorre todas las direcciones posibles del bus I2C:

```cpp
for(address = 1; address < 127; address++)
```

Las direcciones I2C válidas van de:
- 1 a 126.

La dirección 0 se reserva para funciones especiales.

---

## Intento de comunicación

```cpp
Wire.beginTransmission(address);
error = Wire.endTransmission();
```

Para cada dirección:
- la ESP32 intenta iniciar una comunicación,
- y comprueba si algún dispositivo responde.

---

## Dispositivo encontrado

```cpp
if (error == 0)
```

Si `error` vale 0:
- significa que un dispositivo ha respondido correctamente,
- y se imprime su dirección en hexadecimal.

Ejemplo:

```text
I2C device found at address 0x3C !
```

---

## Error desconocido

```cpp
else if (error == 4)
```

Si se produce un error desconocido:
- se muestra la dirección donde ocurrió.

---

## Resultado del escaneo

Si no se encuentra ningún dispositivo:

```text
No I2C devices found
```

Si se encuentran dispositivos:

```text
done
```

---

## Repetición del escaneo

```cpp
delay(5000);
```

El escaneo se repite cada 5 segundos.

Esto permite conectar o desconectar dispositivos y comprobar si aparecen en el monitor serie.

---

# 🚀 Guía de uso

## 1. Conectar el módulo I2C

Conectar el dispositivo siguiendo esta tabla:

| Módulo | ESP32 |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SDA | GPIO21 |
| SCL | GPIO22 |

---

## 2. Abrir el proyecto en VS Code

Abrir el proyecto con:
- Visual Studio Code,
- extensión PlatformIO.

---

## 3. Compilar y subir el código

Compilar y cargar el programa en la ESP32.

---

## 4. Abrir el monitor serie

Configurar:

```ini
monitor_speed = 115200
```

---

## 5. Ver el resultado

El monitor serie mostrará algo similar a:

```text
I2C Scanner
Scanning...
I2C device found at address 0x3C !
done
```

---

# ✅ Resultado esperado

Si el dispositivo está bien conectado, debe aparecer su dirección I2C.

Ejemplos habituales:

| Dispositivo | Dirección típica |
|---|---|
| OLED SSD1306 | 0x3C |
| AHT10 | 0x38 |
| BME280 | 0x76 / 0x77 |
| DS3231 | 0x68 |

---

# ⚠️ Posibles errores

## No aparece ningún dispositivo

Puede deberse a:
- SDA y SCL intercambiados,
- falta de alimentación,
- GND no conectado,
- dirección incorrecta,
- módulo dañado,
- uso de pines diferentes a los esperados.

---

## Direcciones raras o errores

Puede deberse a:
- cables flojos,
- alimentación inestable,
- bus I2C demasiado largo,
- falta de resistencias pull-up.

---

# 📚 Conceptos aprendidos

Durante esta práctica se han trabajado:
- Comunicación I2C.
- Uso de la librería `Wire`.
- Direccionamiento de dispositivos.
- Bus maestro-esclavo.
- Monitor serie.
- Detección de periféricos.
- Depuración de conexiones hardware.

---

# 🏁 Conclusión

La práctica demuestra cómo utilizar la ESP32 para escanear el bus I2C y detectar dispositivos conectados. Este procedimiento es fundamental antes de trabajar con sensores o pantallas I2C, ya que permite comprobar el montaje físico y conocer la dirección exacta del dispositivo.