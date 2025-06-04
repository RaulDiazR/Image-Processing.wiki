## Resultados obtenidos

Cómo se mencionó previamente, se iba a realizar la ejecución de 600 imágenes, dentro de este sistema de Master - Slave (Maestro - Esclavo) donde cada imágen iba a ser procesada con los siguientes filtros:
- Escala de grises
- Espejo vertical
- Espejo horizontal
- Espejo vertical en escala de grises
- Espejo horizontal en escala de grises
- Efecto de blurring #El efecto en este aspecto va a depender del valor que se le de al Kernel

Al hacer la ejecución de nuestra granja de computadoras para las 600 imágenes, se obtuvieron las siguientes métricas:

 ```
        --- Reporte Final ---
        Kernel utilizado para desenfoque: 155 #Valor máximo
        Total de localidades leídas: 253,840,626,252,000
        Total de localidades escritas: 63,380,930,400
        Tiempo total de ejecución: 46 min 24.12 s
        Velocidad : 519.6 GB/s
        MIPS estimados: 1,823,065,185
        ```

## Análisis



