# 1.Introduccion
El SLA Bike es un prototipo de luz de bicicleta que aumenta tu seguridad en la carretera.Este prototipo de luz de carretera que consta de varios sensores que se activan al surgir imprevistos en la carretera y que pueden llegarte a  salvarte la vida en momentos determinados.Lleva incorporados dos luces de direccion para poder avisar al coche o vehiculo que hay detrás de que direccion quieres tomar para evitar confusiones es giros o posibles adelantamientos inseguros.Es un sensor fiable y muy aprobechable para la gente que le gusta hacer largas travesias en bicicleta como para el dia a dia.

# 2.Objetivo
El objetivo de este proiecto era conseguir una luz de carretera que a demas de proteger al ciclista respetara a los conductores que van por la carretera evitando ceguera por la luz.El objetivo aparte de proteger al ciclista quiere fomentar la seguridad en la carretera y sobre todo de otros vehiculos que no son coches,para prevenir los muchos acccidentes que hay hoy en dia por culpa de no haber visto al ciclista por la iluminacion que llevaba o por haberse acercado mucho al ciclista.

# 3.	MEMORIA DE FUNCIONAMIENTO
Este circuito se compone especialmente de estos elementos:
## 3.1.	Sensor HC-SR04
El sensor HC-SR04 es una excelente opción como sensor de distancia ultrasónico. Su relación de costo/beneficio lo hace óptimo para un gran abanico de aplicaciones.

El uso de este módulo es bastante sencillo debido a que se toda la electrónica de control, transmisión y recepción se encuentra contenida en PCB. El usuario solamente debe enviar un pulso de disparo y medir en tiempo alto del pulso de respuesta, solamente se requieren 4 hilos para completar la interfaz con el módulo de sensor HC-SR04.

El HC-SR04 es compatible con la mayoría de los microcontroladores del mercado, incluyendo el Arduino UNO, Arduino MEGA y otras tarjetas compatibles que funcionen con 5 volts. Existen librerías para este módulo que hacen que la parte del software quede resuelta de manera muy sencilla.

El HC-SR04 es un sensor ultrasónico de bajo costo que no sólo puede detectar si un objeto se presenta, como un sensor PIR (Passive Infrared Sensor), sino que también puede sentir y transmitir la distancia al objeto.

Tienen dos transductores, básicamente, un altavoz y un micrófono.
 Ofrece una excelente detección sin contacto (remoto) con elevada precisión y lecturas estables en un formato fácil de usar.

El funcionamiento no se ve afectado por la luz solar o el material negro como telémetros ópticos (aunque acústicamente materiales suaves como telas pueden ser difíciles de detectar).

La velocidad del sonido en el aire (a una temperatura de 20 °C) es de 343 m/s. (por cada grado centígrado que sube la temperatura, la velocidad del sonido aumenta en 0,6 m/s).

![HC-SR04](https://www.makerfabs.com/image/cache/makerfabs/HC-SR04%20Ultrasonic%20Range%20Measurement%20Module/HC-SR04%20Ultrasonic%20Range%20Measurement%20Module_2-1000x750.jpg)

## Características del HC-SR04 Sensor de distancia ultrasónico:<br/>
-Alimentación de 5 volts<br/>
-Interfaz sencilla: Solamente 4 hilos Vcc, Trigger, Echo, GND<br/>
-Rango de medición:2 cm a 400 cm<br/>
-Corriente de alimentación: 15 mA<br/>
-Frecuencia del pulso: 40 Khz<br/>
-Apertura del pulso ultrasónico: 15º<br/>
-Señal de disparo: 10uS<br/>
-Dimensiones del módulo: 45x20x15 mm.<br/>

## Características técnicas:
Los módulos incluyen transmisores ultrasónicos, el receptor y el circuito de control.
## Número de pines:

o   VCC: Alimentación +5V (4.5V min – 5.5V max)<br/>
o   TRIG: Trigger entrada (input) del sensor (TTL)<br/>
o   ECHO: Echo salida (output) del Sensor (TTL)<br/>
o   GND<br/>
-Corriente de reposo: < 2mA<br/>
-Corriente de trabajo: 15mA<br/>
-Ángulo de medición: 30º<br/>
-Ángulo de medición efectivo: < 15º<br/>
-Detección de 2cm a 400cm o 1" a 13 pies (Sirve a más de 4m, pero el fabricante no garantiza una buena medición).<br/>
-“Resolución” La precisión puede variar entre los 3mm o 0.3cm.<br/>
-Dimensiones: 45mm x 20mm x 15mm<br/>
-Frecuencia de trabajo: 40KHz<br/>

![Timing Char](http://panamahitek.com/wp-content/uploads/2014/06/sensor_timing_chart.png)

## Funcionamiento:

-Enviar un Pulso "1" de al menos de 10uS por el Pin Trigger (Disparador).<br/>
-El sensor enviará 8 Pulsos de 40KHz (Ultrasonido) y coloca su salida Echo a alto (seteo), se debe detectar este evento e iniciar un conteo de tiempo.<br/>
-La salida Echo se mantendrá en alto hasta recibir el eco reflejado por el obstáculo a lo cual el sensor pondrá su pin Echo a bajo, es decir, terminar de contar el tiempo.<br/>
-Se recomienda dar un tiempo de aproximadamente 50ms de espera después de terminar la cuenta.<br/>
-La distancia es proporcional a la duración del pulso y puedes calcularla con las siguiente formula (Utilizando la velocidad del sonido = 340m/s)<br/>
-Distancia en cm (centímetros) = Tiempo medido en us x 0.017<br/>

## Advertencias:

-Tener en cuenta, que la distancia que recorre la onda es dos veces (x2) la distancia del objeto, al usar: “distancia recorrida = velocidad x tiempo transcurrido”<br/>
-Conecte el pin GND primero antes de suministrar alimentación a VCC.<br/>
-Por favor, asegúrese de que la superficie del objeto a detectar debe tener al menos 0,5m para un mejor rendimiento.<br/>
## 3.2.Sensor LDR

![LDR](https://ingenieriaelectronica.org/wp-content/uploads/Componentes-de-una-Fotorresistencia.jpg)

La fotorrestencia es un componente electrónico muy utilizado y visto en la materia de optoelectrónica, este pequeño componente posee una resistencia interna variable la cual aumenta o disminuye dependiendo de la luz que este incidiendo en el.

La resistencia de un fotoresistor disminuye si hay un aumento en la intensidad de luz, por el caso contrario si la intensidad de luz disminuye la resistencia aumenta. A este componente también se le conoce como: Fotoconductor, célula fotoeléctrica o resistor dependiente de la luz.

Se utilizan las siglas LDR para así nombrar a las fotorresistencias convencionales, estas siglas significan: light-dependent resistor (Resistencia dependiente de la luz).

![Simbologia](https://ingenieriaelectronica.org/wp-content/uploads/Simbologia-del-LDR-o-Fotorresistencia.png)

## Caracteristicas y funcionamiento de las fotorresistencias

Los fotorresistores basan su funcionamiento en el conocido efecto fotoeléctrico, este efecto nos dice que los fotónes que componen la luz chocan contra los electrones de un metal, de esta forma arrancan o desplazan sus átomos, en este proceso los electrones del metal están en constante movimiento y esto da paso a una corriente eléctrica.

Un fotorresistor por lo general esta hecho de un semiconductor de alta resistencia, el material utilizado para la fabricación de estos elementos es el Sulfuro de Cadmio. Si nos apegados al párrafo anterior podemos comprender que cuando inciden los fotónes en el LDR, los fotones son absorbidos debido a la elasticidad del material semiconductor, esto dota a los electrones de la suficiente energía para saltar la banda de conducción, el hueco dejado por el electrón y el mismo electrón se vuelven conductores eléctricos y de este modo la resistencia del fotorresitor disminuye.

Otra característica de los LDR es que solo se recomienda su uso para la detección de señales luminosas que no varíen con rapidez, esto debido a que el LDR posee un tiempo de respuesta de una décima de segundo, esto en algunos casos puede no tener los resultados deseados si se trabajan con tiempos más cortos.

Los valores de la resistencia para estos dispositivos varían dependiendo del uso que le demos y la luz disponible, los valores típicos varían entre 1 MΩ, o más, en la oscuridad y 100 Ω con luz brillante.

Actualmente existen 2 tipos de fotorresitencias, estas se clasifican en lineales y no lineales

## Fotorresistencia lineal: 
Por lo general se les conoce como fotodiodos, sin embargo debido al comportamiento lineal que presentan pueden ser clasificadas dentro de los fotorresistores convencionales. Lo único que diferencia a e estos elementos de los no lineales es que se polariza en inverso.

![Lineal](https://ingenieriaelectronica.org/wp-content/uploads/LDR-lineales.jpg)

## Fotorresistencia no lineal: 
Aquí puede entrar cualquier fotorresitor ya que su funcionamiento no depende de la polaridad con la que se conecte

![No Lineal](https://ingenieriaelectronica.org/wp-content/uploads/Fotorresistencias.jpg)

## Características:

Resistencia (con luz) : ~1k Ohm<br/>
Resistencia (oscuridad): ~10k Ohm<br/>
Vmax : 150V<br/>
Disipación: 100mW max<br/>

## Dimensiones:

Dimensiones del sensor: 2 x 4 x 5mm<br/>
Separación entre pines: 4mm<br/>
Largo de patillas: 31mm<br/>

## 3.3.Buzzer
Zumbador es un transductor electroacústico que produce un sonido o zumbido continuo o intermitente de un mismo tono (generalmente agudo). Sirve como mecanismo de señalización o aviso y se utiliza en múltiples sistemas, como en automóviles o en electrodomésticos, incluidos los despertadores.

Inicialmente este dispositivo estaba basado en un sistema electromecánico que era similar a una campana eléctrica pero sin el badajo metálico, el cual imitaba el sonido de una campana.

Su construcción consta de dos elementos, un electroimán o disco piezoeléctrico y una lámina metálica de acero. El zumbador puede ser conectado a circuitos integrados especiales para así lograr distintos tonos.

Cuando se acciona, la corriente pasa por la bobina del electroimán y produce un campo magnético variable que hace vibrar la lámina de acero sobre la armadura, o bien, la corriente pasa por el disco piezoeléctrico haciéndolo entrar en resonancia eléctrica y produciendo ultrasonidos que son amplificados por la lámina de acero.

Los buzzer activos, en ocasiones denominados zumbadores, son dispositivos que generan un sonido de una frecuencia determinada y fija cuando son conectados a tensión.En oposición, los buzzer pasivos necesitan recibir una onda de la frecuencia.

![buzzer](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTciHOux2XpysQFIHYv6UfnAKsB50CZlfwRdPGtMIN3UCBeaZAo)

## Características:

Peso:	4 g<br/>
Color:	negro
Temperatura de trabajo:	-20 +70ºC<br/>
Tensión de trabajo:	3-24 VDC<br/>
Tensión nominal:	12 VDC<br/>
Frecuencia de resonancia:	3'5 kHz<br/>
Corriente máxima:	10 mA<br/>
Nivel sonoro:	85 dB a 30 cm<br/>
Material cuerpo:	ABS<br/>
Tipo sonido:	continuo<br/>

## 3.4.Arduino Nano

![Arduino Nano](https://images-na.ssl-images-amazon.com/images/I/51oYEG4MukL._SX355_.jpg)

Este Arduino es la versión mas pequeña del Arduino uno. Basada en el Atmega328 SMD. Esta version esta pensada para usar en protoboard. las disposicion de sus pines facilitan la conexion de los componentes si necesidad de muchos cables. La otra gran ventaja por mas obvia que parezca esta en su tamao, durante algun tiempo fue la placa mas pequeña de todas, luego superada por el Arduino Micro(basada en el chip del leonardo) y el Arduino Mini Pro(basado tambien en el Atmega328).

![Pines](https://saber.patagoniatec.com/wp-content/uploads/2014/06/ARDUINO-NANO-V3.0.jpg)

## Alimentación:

El Arduino Nano puede ser alimentado usando el cable USB Mini-B , con una fuente externa no regulada de 6-20V (pin 30), o con una fuente externa regulada de 5V (pin 27). La fuente de alimentación es seleccionada automáticamente a aquella con mayor tensión.

El chip FTDI FT232RL que posee el Nano solo es alimentado si la placa esta siendo alimentada usando el cable USB. como resultado, cuando se utiliza una fuente externa (no USB), la salida de 3.3V (la cual es proporcionada por el chip FTDI) no está disponible y los pines 1 y 0 parpadearán si los pines digitales 0 o 1 están a nivel alto.

## Memoria

El ATmega 328 posee 32KB, (también con 2 KB usados por el bootloader). Posee también 2 KB de SRAM y 1KB de EEPROM.

## Entrada Y Salida

![Pines](https://saber.patagoniatec.com/wp-content/uploads/2014/06/nano1.png)

Cada uno de los 14 pines digitales del Nano puede ser usado como entrada o salida, usando las funciones pinMode(),digitalWrite(), y digitalRead(). Operan a 5 voltios. Cada pin puede proveer o recibir un máximo de 40mA y poseen una resistencia de pull-up (desconectada por defecto) de 20 a 50 kOhms. Además algunos pines poseen funciones especializadas:

Serial: 0 (RX) y 1 (TX). (RX) usado para recibir y (TX)usado para transmitir datos.Estos pines están conectados a los pines correspondientes del chip USB-a-TTL de FTDI.

Interrupciones Externas: pines 2 y 3. Estos pines pueden ser configurados para activar una interrupción por paso a nivel bajo, por flanco de bajada o flanco de subida, o por un cambio de valor. Mira la función attachInterrupt()para más detalles.
PWM: pines 3, 5, 6, 9, 10, y 11. Proveen de una salida PWM de 8-bits cuando se usa la función analogWrite().
SPI: pines 10 (SS), 11 (MOSI), 12 (MISO), 13 (SCK). Estos pines soportan la comunicación SPI, la cual, a pesar de poseer el hardware, no está actualmente soportada en el lenguaje Arduino.
LED: Pin 13. Existe un LED conectado al pin digital 13. Cuando el pin se encuentra en nivel alto, el LED está encendido, cuando el pin está a nivel bajo, el LED estará apagado.
El Nano posee 8 entradas analógicas, cada unas de ellas provee de 10 bits de resolución (1024 valores diferentes). Por defecto miden entre 5 voltios y masa, sin embargo es posible cambiar el rango superior usando la funciónanalogReference(). También, algunos de estos pines poseen funciones especiales:

I2C: Pines 4 (SDA) y 5 (SCL). Soporta comunicación I2C (TWI) usando la librería Wire (documentación en la web Wiring).
Hay algunos otros pines en la placa:

AREF. Tensión de referencia por las entradas analógicas. Se configura con la función analogReference().
Reset. Pon esta linea a nivel bajo para resetear el microcontrolador. Normalmente se usa para añadir un botón de reset que mantiene a nivel alto el pin reset mientras no es pulsado.
## Comunicación:

El Arduino Nao tiene algunos métodos para la comunicación con un PC, otro Arduino, u otros microcontroladores. El ATmega328 poseen un módulo UART que funciona con TTL (5V)el cual permite una comunicación vía serie, la cual está disponible usando los pines 0 (RX) y 1 (TX). El chip FTDI FT232RL en la placa hace de puente a través de USB para la comunicación serial y los controladores FTDI (incluidos con el software de Arduino) provee al PC de un puerto com vitual para el software en el PC. El software Arduino incluye un monitor serial que permite visualizar en forma de texto los datos enviados desde y hacia la placa Arduino. Los LEDs RX y TX en la placa parpadearán cuando los datos se estén enviando a través del chip FTDI y la conexión USB con el PC (Pero no para la comunicación directa a través de los pines 0 y 1)

La librería SoftwareSerial permite llevar a cabo una comunicación serie usando cualquiera de los pines digitales del Nano.

El ATmega328 también soporta comunicación I2C (TWI) y SPI. El software Arduino incluye la librería Wire para simplificar el uso del bus I2C; mira la documentación para más detalles. Para usar la comunicación SPI, por favor mira la hoja de datos del ATmega328.

Hay una version mas antigua, la 2.3, en que el nano esta basado en el chip Atmega168. Aca podemos ver su datasheet & schematic.
## 3.5.Foco LED
Un led es un diodo que emite luz, y esto ocurre solamente para ciertas combinaciones de materiales. La emisión de luz se produce en la unión P-N, (en un lado el semiconductor se comporta como P, y en el otro lado como N, siendo P= exceso de huecos yN= exceso electrones ). Además, es necesario que la corriente que traspasa al diodo led sea capaz de movilizar los electrones de forma que salten de una órbita a otra, (buscando los huecos disponibles) y produciendo choques entre ellos, y una liberación de energía, siempre en forma de calor y también como luz visible, de diferentes longitudes de onda.

Pero también ese calor, no aprovechable (producto de los choques de electrones), afecta a la producción de luz y a la vida del led, degradándolo rápidamente. Por eso, la forma en que se construye el diodo, cómo se unen los semiconductores y cómo son las conexiones, determina las prestaciones del led desde el primer día y la longevidad del componente.

![Foco Led](https://images-na.ssl-images-amazon.com/images/I/714xKpsv-GL._SY355_.jpg)

## 4.PUESTA EN MARCHA Y AJUSTES
## PASO 1
Todo empezo programando en Arduino el sensor HC-SR04 en Arduino.Lo diseñamos con 3 leds una verde,uno amarillo y uno rojo.Cuando se encendieran los leds con cada led tenia que hacer un sonido diferente el Buzzer cada vez que se acercara mas el sonido seria mas agudo.Tuvimos problemas al instalarlo porque consumian demasiado los led y con los demas componentes,y el sensor HC-SR04 se quedaba sin potencia.Decidimos cambiar el programa para solo usar un led que seria el del foco que se alimenta desde el PIN D11(OUTPUT) del arduino nano que es PWM para poder variar la tension del led.Despues programamos las salidas del sensor HC-SR04 a VCC 5v,TRIGER PIN D10(OUTPUT),ECHO PIN D9(INPUT) y GND al PIN GND.Por ultimo instalamos el buzzer en el programa dandoles el PIN 6(OUTPUT) que es PWM y el otro PIN del Buzzer al GND.Usamos el puerto serial para visualizar la distancia que emite el HC-SR04 en cada momento.
## Esquemas Montaje:

![Esquema](https://github.com/Erikluzarraga96/Project-Bike/blob/master/Led%2BZumbador%20Montaje.png)

## Programacion Arduino:
> Programa Buzzer Alarma + Led Rojo
```cpp
long dis;//Calculador de distancia
long tiem;//Calculador de posicion
int led1 = 11;//Led Rojo
int buzzer = 6;//Buzzer
void setup( ){
Serial.begin(9600);
pinMode(10, OUTPUT); //salida del pulso generado por el sensor ultrasónico
pinMode(9, INPUT);//entrada del pulso generado por el sensor ultrasónico
pinMode(11, OUTPUT);//alarma de la distancia(encenderá el led)
pinMode(6, OUTPUT);//Buzzer de alarma
}
void loop(){
digitalWrite(10,LOW);//recibimiento del pulso.
delayMicroseconds(5);//Esperamos
digitalWrite(10, HIGH);//envió del pulso.
delayMicroseconds(10);//Esperamos
tiem=pulseIn(9, HIGH);//fórmula para medir el pulso entrante.
dis= long(0.017*tiem);//fórmula para calcular la distancia del sensor ultrasónico.
if(dis>100){ //comparativo para la alarma se ingresa la distancia en la que encenderá o apagara.
digitalWrite(11, LOW);//Alarma Led apagada
digitalWrite(6, LOW);//Alarma Buzzer apagada
}
else
{
digitalWrite(11,HIGH);//Alarma Led encendida
digitalWrite(6, HIGH);//Alarma Buzzer encendida
}
Serial.println("LA DISTANCIA MEDIDA ES:");//Visualizacion el el puerto serial
Serial.println(dis);
Serial.println("cm");
delay(500);
}
```
## Paso 2

Tras conseguir poner la parte de sensor de acercamiento en funcionamiento nos pusimos con la parte del foco que consistia en la luminosidad que tenia que dar el foco Led según la luz que haya en ese momento.Si es de noche el foco alumbrara al maximo para una buena visualizacion y si es de dia el foco iluminara de forma acorde para evitar cegamiento al coche de atrás.Pogramamos el programa para que oscilara la luz entre 0 que seria ninguna luz y diera el maximo de su potencia y 1000 que seria con una luz resplandeciente que daria su minino ya que la potencia maxima a la que trabaja el ldr es de 0 a 1025.Le dimos el PIN D11(OUTPUT) para el foco led que es PWM y el otro PIN a GND.Utilizamos una resistencia de 10K para la variacion de potencia al led desde el LDR y usamos un puerto serial para visualizar el valor que esta dando el LDR en cada momento.
## Esquema Montaje:

![Esquema](https://github.com/Erikluzarraga96/Project-Bike/blob/master/LDR%20control%20luminosidad.PNG)

## Programacion arduino:
>Arduino Sensor LDR + Led
```cpp
/*  TITULO: Control del brillo de un LED a través de un LDR.

  NOTAS:
   - Cátodo(-) del LED (pata más corta) a GND a través de una R=220 omhs.
   - Los LDR tienen dos terminales (intercambiables entre sí), que vamos a denominar LDR(A) y LDR(B).
   - Conexión de los terminales del LDR:
       - LDR(A) conectado a +5V (VCC).
       - LDR(B) conectado a GND a través de una R=10K omhs.
*/

  int LDR = 0;  // PIN analógico A0 para la foto resistencia (LDR)
  int LED = 11; // PIN digital para el LED
  int valor;    // Variable que acumula el valor de la entrada analógica A0
  
  // Ajuste de los valores propios, máximo y mínimo, del LDR.
  int maximo = 1000;  // Valor máximo que da la foto-resistencia en A0 (con plena luz)
  int minimo = 0;  // Valor mínimo que da la foto-resistencia en A0 (sin luz)
  
  void setup()
  {
       Serial.begin(9600);   // Inicializa la comunicación serie
       pinMode(LED, OUTPUT); // PIN digital 11 como salida
  }
  
  void loop()
  {
       // Leemos el valor del LDR
       valor = analogRead(LDR);     
       // Limitamos el valor entre el máximo y el mínimo
       valor = constrain(valor, minimo, maximo);
       // Mostramos a través del monitor serie el valor para ajustar máx y min.
       Serial.println(valor);
       // Acomodamos el valor leido y ajustado, a un valor proporcional entre 0 y 1000
       // - Cuando hay plena luz (máximo) --> Valor = 0
       // - Cuando no hay luz (mínimo) --> Valor = 1000
       valor = map(valor, maximo, minimo, 0, 1000);
       // Aplicamos el valor obtenido a un LED mediante PWM
       analogWrite(LED, valor);         
  } 
```
## PASO 3

Tras conseguir que todo funcionara correctamente probamos todo en la Protoboard antes de ponernos con la PCB.Tras comprobar que todo estaba correcto nos pusimos con la PCB.Montamos todo en proteus y despues creamos la PCB.
## Proteus PCB:

![Proteus PCB](https://github.com/Erikluzarraga96/Project-Bike/blob/master/Proteus%20SLA%20Bike/Captura5.PNG)

![Proteus PCB](https://github.com/Erikluzarraga96/Project-Bike/blob/master/Proteus%20SLA%20Bike/Captura9.PNG)

## Paso 4

Decidimos montar los intermitenes pero no podiamos montarlos controlados por Arduino porque nos limitaba por el consumos asique decidimos montarlo con un integrado 555 que funciona como controlador de de potencia y hace la funcion de intermitente en los leds.
## Esquema Montaje:

![Proteus PCB](https://github.com/Erikluzarraga96/Project-Bike/blob/master/Intermitente.PNG)

## Esquema Proteus:

![Proteus PCB](https://github.com/Erikluzarraga96/Project-Bike/blob/master/Proteus%20SLA%20Bike/Captura22.PNG)

![Proteus PCB](https://github.com/Erikluzarraga96/Project-Bike/blob/master/Proteus%20SLA%20Bike/Captura333.PNG)

## Paso 5
Por ultimo juntaremos los 2 programas para hacer un solo y asi conseguir nuestro Foco Led de bici con sensor de acercamiento y de luminosidad.
## Programa Arduino Completo:
>Programa Final
```cpp
long dis;//Calculador de distancia
long tiem;//Calculador de posicion
int LED = 11;//Led Rojo
int buzzer = 6;//Buzzer
int LDR = A0;//Entrada analogica del LDR
int valor;    // Variable que acumula el valor de la entrada analógica A0
  
// Ajuste de los valores propios, máximo y mínimo, del LDR.
int maximo = 1000;  // Valor máximo que da la foto-resistencia en A0 (con plena luz)
int minimo = 0;  // Valor mínimo que da la foto-resistencia en A0 (sin luz)
  
void setup( ){ 
Serial.begin(9600);
pinMode(10, OUTPUT); //salida del pulso generado por el sensor ultrasónico
pinMode(9, INPUT);//entrada del pulso generado por el sensor ultrasónico
pinMode(11, OUTPUT);//alarma de la distancia(encenderá el led)
pinMode(6, OUTPUT);//Alarma de Buzzer
pinMode(LDR, INPUT);//entrada de pulso del ldr
}
void loop(){
digitalWrite(10,LOW);//recibimiento del pulso.
delayMicroseconds(5);//espermaos
digitalWrite(10, HIGH);//envió del pulso.
delayMicroseconds(10);//esperamos
tiem=pulseIn(9, HIGH);//fórmula para medir el pulso entrante.
dis= long(0.017*tiem);//fórmula para calcular la distancia del sensor ultrasónico.
if(dis>100){ //comparativo para la alarma se ingresa la distancia en la que encenderá o apagara.
digitalWrite(11, LOW);//Led rojo apagado
digitalWrite(6, LOW);//Buzzer apagado
}
else
{
digitalWrite(11,HIGH);//Led rojo encendido
digitalWrite(6, HIGH);//Buzzer encendido
}
// Leemos el valor del LDR
       valor = analogRead(LDR);     
       // Limitamos el valor entre el máximo y el mínimo
       valor = constrain(valor, minimo, maximo);
       // Mostramos a través del monitor serie el valor para ajustar máx y min.
       Serial.println(valor);
       // Acomodamos el valor leido y ajustado, a un valor proporcional entre 0 y 1000
       // - Cuando hay plena luz (máximo) --> Valor = 0
       // - Cuando no hay luz (mínimo) --> Valor = 1000
       Serial.println("LA DISTANCIA MEDIDA ES:");//Visualizamos los valores en el puerto serial
       Serial.println(dis);
       Serial.println("valor");
       delay(500); 
       valor = map(valor, maximo, minimo, 0, 1000);
       // Aplicamos el valor obtenido a un LED mediante PWM
       analogWrite(LED, valor);  
      }       
```
## 5.PRESUPUESTO
Producto	Cantidad	Precio(€)	Total<br/>
Sensor HC-SR04	1	0,60€	0,60€<br/>
Sensor LDR	1	1,05€	1,05€<br/>
Foco Led	1	3,10€	3,10€<br/>
Intermitentes	2	2,55€	5,10€<br/>
Arduino Nano	1	2,35€	2,35€<br/>
Placa PCB	1	1,85€	1,85€<br/>
Buzzer	1	0,80€	0,80€<br/>
Integrado 555	1	0,40€	0,40€<br/>
Resistencia 10K	1	0,05€	0,05€<br/>
Resistencia 1K	3	0,05€	0,15€<br/>
Condensador 100uf-25V	1	0,10€	0,10€<br/>
Pines Rectos	10	0,10€	0,10€<br/>
Lipo Alimentacion	1	10,00€	10,00€<br/>
			TOTAL<br/>
			25,65€<br/>

## 6.CONCLUSIONES
Me parece que es un protipo muy interesante que no hemos podido elaborar tanto como hubiera querido ya que nos a faltado tiempo para poder mejorarlo aun mas.Aun asi me parece que ha quedado bastastante eficaz y puede ser muy intersante su utilizacion en un futuro para las bicicletas.Es proiecto me ha parecido interesante y muy aprobechable para mejorar tanto tu porgramacion en arduino como en funcion a la utilizacion de las diferentes librerias de arduino.Tambien hemos tenido que jugar con el consumo porque el arduino no puede alimentar tantos sensores a la vez.El tema de proteus de crear y mejorar las placas PCB para poder hacer una placa eficaz y bonita.Y sobre todo la utilizacion en diferentes ambitos de materias y sensores que no habiamos usado o que se podian usar en de diferentes maneras.
## 7.REFERENCIAS
## Herramientas y objetos para el proyecto:
https://es.aliexpress.com/?spm=a219c.search0104.1000002.1.65fa6204bZ97Dr
https://tienda.bricogeek.com/

## Librerias para Arduino:
https://github.com/

## Informacion de programas y utilizacion en forma de video explicativo:
https://www.youtube.com/



## Informacion sobre los Sensores utilizados:
http://www.electrontools.com/Home/WP/2016/04/01/como-funciona-el-sensor-ultrasonico-hc-sr04/
https://es.wikipedia.org/wiki/Fotorresistor
https://tienda.bricogeek.com/componentes/299-zumbador-piezo-12mm.html












