Actualmente, se requiere de sistemas de almacenamiento y procesamiento de informaci ́on que sean confi-
ables, donde la raz ́on costo beneficio, permita a las empresas mantenerse a la vanguardia sin problemas en
operaci ́on y costo. Esto ha permitido el surgimiento de varias empresas a nivel mundial que ofrecen sus
servicios de almacenamiento y procesamiento, siendo la de mayor preponderancia en el mercado, AWS.
Sin embargo, para ciertas necesidades de empresas que comienzan operaciones o que sus necesidades no
requieren del estado del arte en las caracteristicas de los servicios b ́asicos ofrecidos, se recomienda hacer
uso de recursos locales de cómputo.

Por este motivo, se plantea realizar un reto en el que un equipo de tres personas dise ̃nan un sistema
distribuido constituido por tres computadoras, capaz de procesar y almacenar informaci ́on. Una de las
tres computadoras es definida como el Master, mientras las otras dos son esclavos. Se define una carpeta
compartida de la que se obtienen archivos de imagen en formato bmp y son procesadas en paralelo por
los tres equipos que conforman el sistema distribuido. El sistema distribuido debe tener acciones a seguir
en caso de que uno o dos de los esclavos fallen y repartir el trabajo entre los equipos que responden al
llamado del Master.