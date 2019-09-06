# Configuración experimental:

El presente informe de laboratorio desarrolla la implementación de un sistema IOT que permite el monitoreo de
la temperatura usando un sensor DS18B20 para realizar la
recolección de datos. Este sensor utiliza el protocolo 1-Wire
para la comunicación con el sistema integrado, por lo tanto su
salida es digital, este protocolo necesita solo un pin de datos
para comunicarse y permite conectar m´as de un sensor en el
mismo bus. Con este sensor podemos medir temperatura desde
los -55C hasta los 125C y con una resolución programable
desde 9 bits hasta 12 bits[1].

![figura.1](https://github.com/Cristancho98/Intermediate_project1/blob/master/Informe%20de%20laboratorio/Imagenes/sensor.png?raw=true)

_Fig. 1. Sensor DS18F20_

El sistema embebido utilizado como controlador del
proyecto es una raspberry pi 3+, un ordenador de placa simple
de bajo coste que permite mediante la unión con distintos
periféricos desarrollar diversos prototipos o soluciones a
distintas problemáticas, particularmente en el desarrollo de
este proyecto se emplea como procesador de información y
controlador de otros dispositivos (periféricos). Para el funcionamiento
de la raspberry es necesario trabajar bajo un
sistema operativo especializado en desarrollo iot, la selección
fue raspbian ya que es el más conocido y utilizado en cuanto
al desarrollo de aplicaciones iot se refiere (Fig. 2).

![figura.2](https://github.com/Cristancho98/Intermediate_project1/blob/master/Informe%20de%20laboratorio/Imagenes/raspberry.png?raw=true)

_figura.2 Raspberry pi 3+_


Al utilizar un led como actuador se debe tener precaución
de no montar el led directamente a Vcc, puesto que de esta
manera el diodo llegara a quemarse, para ello se hace el uso
de una resistencia que va conectado al ánodo del componente,
el valor que se emplee depende de cuanta intensidad lumínica
se quiere ver reflejada en el diodo. Para este caso se emplea
una resistencia de 330 , la cual nos asegura una protección al
led.

El circuito asociado al sensor de temperatura se ve reflejado
en la (Fig. 3).

![figura.3](https://github.com/Cristancho98/Intermediate_project1/blob/master/Informe%20de%20laboratorio/Imagenes/Esquem%C3%A1tico.png?raw=true)

_figura.3:Circuito de funcionamiento del sensor de temperatura_

# video  de validación:
[video funcionamiento y test](https://youtu.be/U2eVAcsBwuA)