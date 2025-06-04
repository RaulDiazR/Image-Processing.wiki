## Comparativa de Máquinas Virtuales y Costos

Para la implementación de nuestra granja de computadoras, utilizamos un conjunto de máquinas virtuales con especificaciones variadas. A continuación, se detalla la configuración de cada equipo y una comparativa de los costos operativos mensuales, contrastándolos con las estimaciones de servicios en la nube como AWS, Google Cloud y Microsoft Azure.

### Especificaciones de las Máquinas Virtuales Utilizadas

A continuación, se presentan las características técnicas de cada una de las máquinas virtuales que conforman nuestra infraestructura:

| Equipo | PC 1 - Raúl (Maestro) | PC 2 - David (Esclavo) | PC 3 - Daniel (Esclavo) | PC 4 - Iann (Esclavo) |
| :------ | :-------------------- | :--------------------- | :---------------------- | :-------------------- |
| **CPUs** | 4 | 2 | 2 | 2 |
| **Frecuencia de reloj** | 3.10 GHz | 2.10 GHz | 2.10 GHz | 2.21 GHz |
| **SO** | Ubuntu 24.04.2 | Ubuntu 24.04.2 | Ubuntu 24.04.2 | Ubuntu 24.04.2 |
| **RAM** | 16.0 GB | 4.00 GB | 6.0 GB | 10.0 GB |
| **Energía** | 170 W | 45 W | 45 W | 240 W |

### Comparativa de Costos Mensuales

Para evaluar la eficiencia económica de nuestra solución on-premise, realizamos una comparativa de los costos de operación mensuales por equipo, contrastándolos con las estimaciones de precios para configuraciones equivalentes en las principales plataformas de la nube.

| Equipo | Costo de Operación (USD) | AWS (USD) | Google Cloud (USD) | Microsoft Azure (USD) |
| :----- | :----------------------- | :-------- | :----------------- | :-------------------- |
| PC 1 | 1.59 | 0.76 | 11.38 | 29.63 |
| PC 2 | 0.43 | 0.76 | 3.99 | 16.29 |
| PC 3 | 0.43 | 0.76 | 4.41 | 16.29 |
| PC 4 | 2.12 | 0.76 | 5.25 | 21.31 |
| **Total** | **4.60** | **3.04** | **25.03** | **83.52** |

### Comparativa de Workstations Adicionales

Además de las máquinas virtuales utilizadas en nuestro experimento, se consideraron otras workstations para fines comparativos, evaluando sus especificaciones técnicas y los costos operativos asociados, tanto en un entorno local como en plataformas de nube.

#### Especificaciones de Workstations Adicionales

| Equipo | Lenovo Thinkstation P3 Tiny | Lanix Titan Mini | Xtreme PC Gaming Dragonfly White |
| :------ | :-------------------------- | :--------------- | :------------------------------- |
| **CPUs** | 8 | 8 | 12 |
| **Frecuencia de reloj** | 2.10 - 5.30 GHz | 1.20 - 4.40 GHz | 3.50 - 5.00 GHz |
| **SO** | Windows 11 Pro | - | Windows 11 Prueba |
| **RAM** | 16.00 GB | 16.0 GB | 32.0 GB |
| **Energía** | 180 W | 40 W | 140 W |

#### Comparativa de Costos Mensuales (Workstations Adicionales)

| Equipo | Costo de Operación (USD) | AWS (USD) | Google Cloud (USD) | Microsoft Azure (USD) | Costo de la Máquina (USD) |
| :----- | :----------------------- | :-------- | :----------------- | :-------------------- | :----------------------- |
| Lenovo | 1.17                     | 1.76      | 79.91              | 129.63                | 1,949.41                 |
| Lanix  | 0.39                     | 0.76      | 15.95              | 70.75                 | 505.67                   |
| Gamer  | 1.36                     | 1.76      | 121.55             | 95.87                 | 585.36                   |

