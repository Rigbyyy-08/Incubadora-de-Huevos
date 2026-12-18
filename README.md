# 🥚 Incubadora Automática de Huevos

Proyecto electrónico de una incubadora artificial para huevos de gallina, con capacidad para hasta 4 huevos.

El sistema está basado en un microcontrolador ESP32-C3 Mini, encargado de supervisar y controlar el funcionamiento de la incubadora durante el proceso de incubación.

⚙️ Funcionamiento

Temperatura: dos sensores DHT22 registran las condiciones internas y el ESP32 controla una resistencia calefactora para mantener una temperatura objetivo de 37,7 °C.

Humedad: se mide y monitorea mediante los sensores DHT22.

Ventilación: un ventilador favorece la circulación del aire.

Volteo: un motor acciona el mecanismo de movimiento de los huevos y se detiene automáticamente desde el día 18.

🔧 Contenido del repositorio

《Código fuente en C/C++ para ESP32.》

《Esquemáticos electrónicos.》

《Diseño del circuito impreso (PCB) realizado en KiCad.》

《Tecnologías: ESP32-C3 Mini · Arduino IDE · C/C++ · KiCad.》

Proyecto desarrollado para la materia Montaje de Proyecto Electrónico, E.E.S.T. N.º 5 «2 de Abril» – Temperley, 2026.
