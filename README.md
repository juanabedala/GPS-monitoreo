# 🚜 Sistema GPS para Seguimiento de Activos y Maquinaria Agrícola

Dispositivo IoT de posicionamiento satelital en tiempo real y plataforma web de monitoreo, diseñado y probado en producción para el seguimiento de tractores e implementos agrícolas en labores de precisión (aplicaciones fitosanitarias y siembra en viñedos y montes frutales).

---

## 🌱 Problema Agronómico y Solución

* **El Problema:** En la gestión de viñedos y montes frutales, supervisar manualmente el recorrido, los tiempos operativos y la cobertura real de la maquinaria en cada cuadro resulta complejo, dificultando la trazabilidad de labores críticas como las aplicaciones fitosanitarias o la siembra.
* **La Solución:** Un nodo GPS embebido de bajo costo y alta confiabilidad, integrado directamente al sistema eléctrico del tractor, que transmite la ubicación y el estado operativo en tiempo real hacia una plataforma online para su visualización y auditoría histórica.

---

## ⚙️ Estado del Proyecto: En Producción

El sistema se encuentra **validado en campo y operando activamente** en:
* Seguimiento de **aplicaciones fitosanitarias** en viñedos y montes frutales.
* Monitoreo de labores de **siembra en viñedos**.
* Control de recorridos, posicionamiento y trazabilidad de tractores.

---

## 🏗️ Arquitectura del Sistema

1. **Hardware Embarcado (Unidad en Tractor):**
   * **Módulo GNSS:** u-blox **M9N** (alta precisión y rápida adquisición satelital en entornos agrícolas).
   * **Microcontrolador:** **ESP32 Mini** encargado de la lectura de tramas GNSS, gestión energética y transmisión de datos.
   * **Alimentación Inteligente:** Se energiza directamente a través del sistema eléctrico del tractor y se apaga automáticamente al cortar el contacto, evitando el consumo de batería en reposo y eliminando la necesidad de intervención del operario.
2. **Plataforma Online (Visualización y Seguimiento):**
   * Interfaz web en tiempo real para visualizar la ubicación actual de la maquinaria, recorridos históricos y cobertura de las labores realizadas en el campo.

---

## 💻 Stack Tecnológico

* **Hardware:** u-blox M9N, ESP32 Mini, integración eléctrica automotriz/agrícola.
* **Software / Cloud:** Plataforma web online de monitoreo y visualización geoespacial.
* **Aplicación:** Agricultura de Precisión, Telemetría y Gestión de Flotas Agrícolas.

---

## 📸 Hardware y Plataforma en Acción

*Espacio para agregar capturas:*
* `![Unidad GPS instalada en tractor](./ruta-a-foto-hardware.jpg)`
* `![Plataforma de seguimiento en campo](./ruta-a-captura-plataforma.jpg)`

---

## 🔒 Nota sobre Propiedad Intelectual

> **Todos los derechos reservados.** Por motivos de propiedad intelectual y uso comercial en producción, el firmware del microcontrolador, el diseño electrónico y el código fuente de la plataforma web se mantienen en repositorios privados. Disponible para demostraciones técnicas bajo solicitud.

---

## 👤 Autor

**Juan Abedala**  
*Ingeniero Agrónomo | Posgrado en Robótica e Inteligencia Artificial*  
* GitHub: [@Juanabedala](https://github.com/Juanabedala)
