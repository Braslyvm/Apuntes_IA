# 📘 Planificación de CPU

La **planificación de CPU** es un mecanismo fundamental en los sistemas operativos multiprogramados, ya que permite administrar eficientemente el uso del procesador.

## ⚙️ Objetivos de la planificación
- Maximizar el uso del CPU  
- Permitir la conmutación entre procesos  
- Mejorar el rendimiento del sistema  

---

## 📊 Criterios para planificar

- **Uso del CPU:** mantener el CPU ocupado la mayor parte del tiempo  

- **Tasa de procesamiento (throughput):**  
  Número de procesos que se completan por unidad de tiempo  

- **Tiempo de respuesta:**  
  Tiempo desde que se envía una solicitud hasta que se obtiene la primera respuesta  

- **Tiempo de ejecución (turnaround time):**  
  Tiempo total desde que un proceso inicia hasta que termina  

- **Tiempo de espera:**  
  Tiempo que un proceso permanece en la cola esperando ser ejecutado  
  👉 Se busca **minimizarlo**

---

## 🔄 Ciclos de CPU y E/S

Un proceso se ejecuta alternando entre ráfagas (**bursts**) de:

- **CPU** → cuando el proceso está siendo ejecutado  
- **Entrada/Salida (E/S)** → cuando el proceso espera operaciones externas  

### 📌 Conceptos clave
- **Ráfaga (burst):** período de uso del CPU o de espera de E/S  
- **Tiempo de ejecución:** depende de las ráfagas de CPU  
- **Ciclo de ejecución:** secuencia de ráfagas CPU ↔ E/S  


👉 La duración de la ráfaga de CPU determina el tiempo de ejecución del proceso.

---

## 🧩 Planificador de CPU

Cuando el CPU queda inactivo, el **planificador a corto plazo** selecciona un proceso de la cola de listos para ejecutarse.

### 📊 Algoritmos de planificación
- **FCFS (First Come, First Served)**
- **SJF (Shortest Job First)**
- **SRT (Shortest Remaining Time)**
- **SPN (Shortest Process Next)**
- **HRRN (Highest Response Ratio Next)**
- **Por prioridad**
- **Por turnos (Round Robin)**

📌 *Nota: Parte del proyecto consiste en implementar estos algoritmos en Python.*

---

## 🤝 Planificación cooperativa

Permite que un proceso ceda voluntariamente el CPU.

### ✔️ Ocurre cuando:
- El proceso pasa de **ejecución → espera**
- Se asigna el CPU a otro proceso  

---

## ⚡ Planificación apropiativa (preemptiva)

El sistema operativo puede interrumpir procesos.

### ✔️ Permite:
- Cambiar de **ejecución → preparado** por una interrupción  
- Cambiar de **espera → preparado**  
- Asignar el CPU a otro proceso cuando:
  - Un proceso termina  
  - Llega uno con mayor prioridad  

---

## 🚀 Despachador (Dispatcher)

Módulo encargado de dar control del CPU al proceso seleccionado por el planificador.

### 🔧 Funciones:
- Cambio de contexto  
- Cambio a modo usuario  
- Salto a la instrucción correcta del programa  