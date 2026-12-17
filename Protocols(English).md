# **Communication Protocols for Robotics and Embedded Systems** 

_Explanatory guide: the protocols from the video (Part I) and additional protocols (Part II)_ 

### **<mark>PART I · PROTOCOLS FROM THE VIDEO: UART, I2C AND SPI</mark>** 

## **1. Introduction: parallel and serial transmission** 

There are two basic approaches to moving data between two circuits. In parallel transmission, several bits are sent at once, each over its own wire, together with a clock or control line. It is fast over short distances, but it needs many wires and suffers from timing skew between lines as speed or length increases. 

In serial transmission, bits are sent one after another over a single data line. Fewer pins and wires are used, wiring is simpler, and very high speeds can be reached. For this reason, modern microcontrollers and integrated circuits almost always communicate using serial protocols. 



<!-- Start of picture text -->
Transmisión paralela Transmisión serie<br>-D0.<br>-D1.<br>D2<br>D3<br>Emisor D4 Receptor Emisor Receptor<br>DATOS<br>-D5.<br>-D6<br>un bit tras otro<br>-D7.<br>CLK<br>9 hilos: 8 bits a la vez + reloj 1 hilo de datos (+ masa común)<br><!-- End of picture text -->

**_Figure 1._** _Parallel transmission (one wire per bit, plus a clock) versus serial transmission (a single data wire)._ 

A protocol is the set of rules that determine how those bits are interpreted: when a message starts and ends, at what speed it is sent, who talks and who listens, and how the data is grouped. To debug these buses, logic analyzers or oscilloscopes are used to capture the signals and decode them according to the chosen protocol. 

The video focuses on the three most common serial protocols: UART, I2C and SPI. 

## **2. UART** 

UART (Universal Asynchronous Receiver/Transmitter) is the simplest serial protocol. It connects two devices directly using two data lines, TX (transmit) and RX (receive), plus a common ground. The connections are crossed: the TX of one goes to the RX of the other. 



<!-- Start of picture text -->
Dispositivo A Dispositivo B<br>X⊥ X⊥<br>RX RX<br>GND GND<br>El TX de cada dispositivo va al RX del otro; la masa (GND) es común<br><!-- End of picture text -->

**_Figure 2._** _UART connection between two devices: each device's TX goes to the other's RX, with a common ground (GND)._ 

### **Asynchronous operation** 

There is no clock line. Transmitter and receiver agree in advance on the same speed, the baud rate (for example 9600 or 115200 baud), and each measures time with its own internal clock. So that the receiver knows when each piece of data begins, the frame includes start and stop bits. 

### **Frame format** 

- **Idle line:** stays at a high level when nothing is being transmitted. 

- **Start bit:** a single low-level bit that signals the beginning of a frame and lets the receiver synchronize. 

- **Data bits:** normally 8, although it can usually be configured between 5 and 9. They are usually sent starting with the least significant bit. 

- **Parity bit (optional):** allows simple errors to be detected. With even or odd parity, the bit is set so that the number of ones is even or odd; the receiver checks that this holds. 

- **Stop bit(s):** one or two high-level bits that close the frame and return the line to idle. 

Ejemplo: carácter «A» (0x41), paridad par, 1 bit de parada 



<!-- Start of picture text -->
8 bits de datos (primero el menos significativo)<br>1<br>Reposo START DO D1 D2 D3 D4 D5 D6 D7 Paridad STOP Reposo<br>1 0 0 0 0 0 1 0 0 1<br><!-- End of picture text -->

**_Figure 3._** _UART frame with 8 data bits and even parity (example: the character "A"). The idle line is at a high level._ 

### **Summary** 

UART is simple, needs few pins and does not require a shared clock, but it is limited to point-to-point communication, requires both ends to be configured identically, and is slower than synchronous buses. It is widely used in debug consoles, GPS modules, Bluetooth and serial ports. 

## **3. I2C** 

I2C (Inter-Integrated Circuit) is a synchronous bus designed to connect several integrated circuits using only two wires: SDA (data) and SCL (clock). It supports multiple devices on the same bus. 

### **Basic topology** 

There is one master device that generates the SCL clock and initiates communication, and one or more slaves that respond. All devices share the same two lines, and each slave is distinguished by its unique address. 



<!-- Start of picture text -->
Vcc<br>Las resistencias pull-up (Rp) Ilevan<br>ambas líneas a nivel alto<br>Rp Rp<br>SCL (reloj)<br>SDA (datos)<br>Esclavo 1 Esclavo 2 Esclavo 3<br>Maestro<br>dir. 0x48 dir. 0x50 dir. 0x68<br><!-- End of picture text -->

**_Figure 4._** _I2C topology: one master and several slaves share SDA and SCL; the pull-up resistors bring the lines to a high level._ 

### **Frame structure** 

- **START condition:** the master pulls SDA low while SCL is high. This is the signal that tells all slaves that a transmission is beginning. 

- **Slave address:** 7 bits (a 10-bit variant also exists) that identify which device is being addressed. 

- **Read/write bit:** comes after the address. A 0 indicates that the master will write to the slave and a 1 that it wants to read from it. 

- **Acknowledge bit (ACK):** on the ninth clock pulse the receiver pulls SDA low to confirm that it received the byte; if it leaves it high, it is a NACK. 

- **Data byte(s):** 8 bits each, each followed by its ACK. Several bytes can be sent in a row within the same transaction. 

- **STOP condition:** the master releases SDA to high while SCL is high, freeing the bus. 



<!-- Start of picture text -->
Dirección (7 bits) R/WACK Byte de datos (8 bits) ACK<br>SCL<br>START STOP<br>SDA<br>A6 A5 A4 A3 A2 A1 A0 R/W ACK D7 D6 D5 D4 D3 D2 D1 D0 ACK<br>0 0 1 0 1 0 0 1 0 1 0<br><!-- End of picture text -->

**_Figure 5._** _I2C frame: START, 7-bit address, R/W bit, ACK, one data byte, ACK and STOP. SDA only changes while SCL is low (except for START and STOP)._ 

As a timing rule, data on SDA may only change when SCL is low and must remain stable while SCL is high. The START and STOP conditions are the only exceptions, since they change SDA while SCL is high. 

### **Open drain and pull-up resistors** 

Devices never drive the line to a high level: they can only pull it to ground or release it (opendrain output). The high level is provided by a pull-up resistor connected to the supply on each line. This avoids short circuits if two devices try to write at the same time. 

The pull-up value is a compromise: if it is too high, the rising edges are slow and limit the speed; if it is too low, the power consumption and the current the devices must sink increase. Typical values are around 4.7 kΩ for 100 kHz and somewhat lower for higher speeds, depending on bus capacitance and voltage. 

### **Modes and speeds** 

- **Standard:** 100 kbit/s. 

- **Fast:** 400 kbit/s. 

- **Fast-mode Plus:** 1 Mbit/s. 

- **High-speed:** 3.4 Mbit/s. 

- **Ultra Fast:** 5 Mbit/s (one direction only). 

### **Summary** 

I2C needs few wires and allows many devices to be connected, with acknowledgment of reception included. In return, it is slower than SPI and has a more complex frame. It is very common in sensors, real-time clocks, EEPROM memories and small displays. 

## **4. SPI** 

SPI (Serial Peripheral Interface) is a synchronous, full-duplex, high-speed bus. It is very common for connecting a microcontroller to memories, converters, displays and other fast peripherals. 

### **Components and nomenclature** 

- **Master (master/controller):** generates the clock and controls the communication. 

- **Slave (slave/peripheral):** responds to the master when selected. 

- **SCLK:** clock line, always generated by the master. 

- **MOSI:** Master Out, Slave In. Data from the master to the slave. 

- **MISO:** Master In, Slave Out. Data from the slave to the master. 

- **CS or SS (Chip/Slave Select):** line that selects which slave is being addressed. 



<!-- Start of picture text -->
SCLK (reloj) MISO (esclavo → maestro)<br>MOSI (maestro → esclavo) CS (uno por esclavo)<br>SCLK<br>MOSI<br>Esclavo 3<br>MISO<br>Maestro CS<br>SCLK<br>MOSI<br>MISO<br>SCLK<br>MOSI<br>Esclavo 2<br>MISO<br>CS3<br>CS<br>CS2<br>CS1<br>SCLK<br>MOSI<br>Esclavo 1<br>MISO<br>CS<br><!-- End of picture text -->

**_Figure 6._** _SPI topology: SCLK, MOSI and MISO are shared among all slaves; each slave has its own CS line._ 

### **Protocol overview** 

The master activates the CS line of the desired slave and generates SCLK pulses. On each pulse, one bit is shifted out on MOSI and, at the same time, another bit on MISO, so the exchange is simultaneous in both directions. SPI defines no addresses, no acknowledgment bits and no fixed frame length: the data format depends on each device. 



<!-- Start of picture text -->
Modo 0 (CPOL = 0, CPHA = 0)<br>CS CS = 0: esclavo seleccionado<br>SCLK<br>MOSI D7 D6 D5 D4 D3 D2 D1 DO<br>MISO D7 D6 D5 D4 D3 D2 D1 DO<br>▲ flanco de subida de SCLK: el receptor muestrea el bit<br><!-- End of picture text -->

**_Figure 7._** _SPI timing diagram in mode 0: with CS active, the master generates SCLK and both ends exchange one bit per pulse (MOSI and MISO at the same time)._ 

### **Slave select (CS)** 

The CS line is usually active low: the slave only listens and responds while CS is low; when it is high, it ignores the bus and keeps its MISO output in high impedance. With several slaves, a separate CS line is normally used for each one, while SCLK, MOSI and MISO are shared. 

### **Clock (SCLK)** 

The master decides the frequency, which can reach several MHz or more, within the limit of the slowest slave. Two parameters, polarity (CPOL) and phase (CPHA), define four SPI modes (0 to 3) that specify the level at which the clock idles and on which edge the data is sampled. Master and slave must use the same mode. 

### **Summary** 

SPI is fast, simple to implement and allows simultaneous communication in both directions. Its drawbacks are that it requires more pins (one extra CS per slave), it includes no acknowledgment of reception, and there is usually a single master. 

## **5. Comparison** 

|**Feature**|**UART**|**I2C**|**SPI**|
|---|---|---|---|
|**Synchronization**|Asynchronous (no<br>clock)|Synchronous (SCL)|Synchronous (SCLK)|
|**Lines**|2 (TX, RX) + GND|2 (SDA, SCL) + GND|4 (SCLK, MOSI, MISO,<br>CS) + GND|
|**Topology**|Point to point|Multi-device bus<br>(master/slaves)|One master; one CS<br>per slave|
|**Addressing**|None|7-bit address in the<br>frame|CS line (no addresses)|
|**Direction**|Full duplex|Half duplex|Full duplex|
|**Acknowledgment**|No (optional parity)|Yes (ACK bit)|No|
|**Typical speed**|Up to hundreds of kbit/s<br>(e.g. 9600–115200<br>baud)|100 kbit/s to 5 Mbit/s<br>depending on mode|Several MHz or more|
|**Best for**|Consoles, GPS,<br>communication<br>modules|Sensors, EEPROM,<br>RTC, small displays|Flash memories,<br>displays, fast<br>ADC/DACs|



**How to choose:** UART when a simple link between two devices is needed; I2C when there are many slow peripherals and you want to save pins; SPI when speed and performance matter most. 

### **<mark>PART II · ADDITIONAL PROTOCOLS</mark>** 

This part extends the guide with other protocols that are very common in robotics, automation and connected systems. It keeps the structure of Part I: what each protocol is, how it works, what its frame or topology looks like and what it is used for. The protocols are grouped by family: fieldbuses and industrial protocols (CAN, EtherCAT, RS-485/Modbus, Dynamixel, PROFINET, EtherNet/IP), high-speed interfaces (USB, MIPI, PCIe), networks and middleware (Ethernet, DDS, MAVLink, MQTT, WebSockets), wireless links (Wi-Fi, Bluetooth/BLE, LoRa) and radio control (CRSF, SBUS). 

## **6. CAN Bus and CAN FD** 

CAN (Controller Area Network) is a serial bus created by Bosch for the automotive industry (ISO 11898 standard) and is now widely used in robotics, machinery and batteries. It allows many nodes to share just two wires without needing a single master. 

### **Main features** 

- **Physical layer:** differential pair CAN_H / CAN_L with a 120 Ω termination resistor at each end of the bus; highly resistant to electrical noise. 

- **Multi-master:** any node can transmit when the bus is free. 

- **Messages, not addresses:** each frame carries an identifier that indicates what it contains and what priority it has; each receiver filters the ones it is interested in. 

- **Lossless arbitration:** if two nodes transmit at the same time, the lowest identifier wins (the dominant bit, 0, overrides the recessive one, 1) and the winning frame is not destroyed. 

- **Speed and distance:** up to 1 Mbit/s over about 40 m; at 125 kbit/s it can reach about 500 m. 

### **Frame format** 

- **SOF:** start-of-frame bit (dominant). 

- **Identifier:** 11 bits in the standard format or 29 in the extended format; defines the priority. 

- **RTR / IDE / r0:** control bits (remote request, extended format, reserved). 

- **DLC:** 4 bits indicating how many data bytes follow. 

- **Data:** 0 to 8 bytes. 

- **CRC:** 15 bits plus a delimiter to detect errors. 

- **ACK:** receivers that have correctly received the frame force a dominant bit. 

- **EOF:** 7 recessive bits that close the frame. In addition, bit stuffing is applied (after five identical bits, one of opposite polarity is inserted) to maintain synchronization. 

### **CAN FD** 

CAN FD (Flexible Data-rate) keeps arbitration at the nominal speed, but allows switching to a higher speed during the data phase (BRS bit) and extends the data field up to 64 bytes. It uses a 17- or 21-bit CRC depending on message size and typically reaches 5–8 Mbit/s in the data phase. A mixed network with classic CAN nodes only works if those nodes tolerate FD frames. 

Bus CAN: dos hilos diferenciales y terminación de 120 Ω en ambos extremos 



<!-- Start of picture text -->
CAN_H<br>120 Ω 20Ω<br>CAN_L<br>Nodo Nodo Nodo opoN<br>(ECU) (ECU) (ECU) (ECU)<br><!-- End of picture text -->

Trama de datos CAN clásico (identificador de 11 bits) 

||Arbitraje (velocida|d nominal)||Fase de datos: más rápid|a en CAN FD (BRS)|No|minal|
|---|---|---|---|---|---|---|---|
|SOF|Identificador<br>(prioridad)|RTR<sup>IDE</sup><br>r0|<sup>DLC</sup>|0-8 bytes<br>Datos|+ delim.<br>CRC|ACK|EOF|
|1|11 bits|1 2|4 bits|0-64 bits|15 + 1 bits|2 bits|7 bits|



Clásico: hasta 8 bytes y 1 Mbit/s · CAN FD: hasta 64 bytes y fase de datos de 5-8 Mbit/s Gana el arbitraje el identificador más bajo (bit dominante = 0) 

**_Figure 8._** _CAN bus with 120 Ω terminations and a classic frame; in CAN FD the data phase is transmitted at a higher speed._ 

### **Summary** 

CAN is robust, deterministic through priorities and inexpensive, ideal for noisy environments with many nodes and short messages. Its limits are the small data size (8 bytes, 64 in FD) and its speed compared with Ethernet. It is used in vehicles, robotic arms, motor controllers and battery management systems (with higher layers such as CANopen or DroneCAN). 

## **7. EtherCAT** 

EtherCAT (Ethernet for Control Automation Technology) is a real-time industrial fieldbus based on Ethernet, standardized in IEC 61158 and managed by the EtherCAT Technology Group. It is designed to control many axes and inputs/outputs with very short cycles. 

### **How it works: "processing on the fly"** 

In a normal Ethernet network, each device receives a frame, processes it and replies with another. In EtherCAT, the master sends a single frame that travels through all the slaves in series. Each slave, using a dedicated chip (ESC, EtherCAT Slave Controller), reads the data addressed to it and writes its own as the frame passes, with a delay of only a few tens of nanoseconds. On reaching the last slave, the frame returns to the master over the second pair of the cable. 

### **Main features** 

- **Master:** a standard Ethernet port and software are enough; the slaves do need ESC hardware. 

- **Timing:** cycles under 100 µs and synchronization through distributed clocks with accuracy below 1 µs. 

- **Topologies:** line, tree, star and redundant ring, without intermediate switches. 

- **Physical layer:** 100 Mbit/s full-duplex Ethernet, EtherType 0x88A4. 

### **Frame structure** 

- **Ethernet header and EtherCAT header:** the latter indicates the length and the type of content. 

- **Datagrams:** one or several, each with a command (read, write, read-write), an address (physical or logical), the data and a working counter (WKC) that each slave increments when it processes it, so the master can verify that all of them have responded. 

- **Application profiles:** CoE (CANopen over EtherCAT), SoE (SERCOS), FoE (file transfer) and EoE (Ethernet over EtherCAT). 

Una sola trama recorre todos los esclavos, que leen y escriben «al vuelo» 



<!-- Start of picture text -->
Trama Ethernet (EtherType 0x88A4) hacia delante<br>Maestro Esclavo 1 Esclavo 2 Esclavo 3 Esclavo 4<br>(Ethernet<br>(ESC) (ESC) (ESC) (ESC)<br>estándar)<br>Retorno por el segundo par del cable (el último esclavo cierra el bucle)<br>Contenido de la trama<br>Cabecera Cab. Datagrama 1 Datagrama 2 FCS<br>Ethernet EtherCAT cmd·dirección·datos·WKC<br><!-- End of picture text -->

##### Contenido de la trama 

**_Figure 9._** _EtherCAT: one frame passes through all the slaves, which read and write their data on the fly, and returns to the master._ 

### **Summary** 

EtherCAT offers excellent latency and synchronization and very efficient use of bandwidth, which is why it dominates in servo drives, CNC machines and robots. In return, it requires specific hardware in each slave and a topology controlled by a single master. 

## **8. RS-485 and Modbus** 

RS-485 and Modbus often appear together but are different things: RS-485 defines how bits are transmitted over the cable (physical layer), and Modbus defines what those bits mean (application protocol). 

### **RS-485 (physical layer)** 

- **Differential signal:** a twisted pair A/B; the receiver interprets the voltage difference, which gives great noise immunity. 

- **Multipoint:** several transmitters and receivers share the same pair. In the 2-wire version it is half-duplex: only one talks at a time; with 4 wires it can be full-duplex. 

- **Distance and speed:** up to about 1200 m at low speeds and up to 10 Mbit/s over short distances. 

- **Wiring:** 120 Ω termination at both ends of the bus and, often, bias resistors to set the idle state. 

- **Connection to a microcontroller:** an RS-485 transceiver converts the UART (TX/RX) into a differential signal, with a control pin that enables transmission. 

### **Modbus (application protocol)** 

Modbus was born in 1979 (Modicon) and remains one of the most widely used industrial protocols. It works on a master/slave (client/server) scheme: the master asks and the slave answers; slaves never speak on their own initiative. 

- **Modbus RTU:** binary over a serial line (RS-485 or RS-232); frames are delimited by silences of at least 3.5 characters and carry a CRC-16. 

- **Modbus ASCII:** the same content as hexadecimal text, starting with ":" and ending with CR/LF, and an LRC check. 

- **Modbus TCP:** over Ethernet (port 502), with an MBAP header instead of the CRC. 

- • **Data model:** coils (1 bit, read/write), discrete inputs (1 bit, read-only), input registers (16 bits, read-only) and holding registers (16 bits, read/write). 

- **RTU frame:** slave address (1–247; 0 = broadcast), function code (e.g. 03 read registers, 06 write one, 10 hex write several), data and CRC-16 with the low byte first. If there is an error, the slave replies with the function code plus 0x80 and an exception code. 

Bus RS-485 multipunto (half-duplex, 2 hilos) con 120 Ω en los extremos 



<!-- Start of picture text -->
A (D+)<br>120Ω 120 Ω<br>B (D-)<br>Esclavo 1 Esclavo 2 Esclavo 3<br>Maestro<br>dir. 1 dir. 2 dir. 3<br><!-- End of picture text -->

##### Trama Modbus RTU (ejemplo: leer 2 registros desde la dirección 0 del esclavo 1) 



<!-- Start of picture text -->
silencio silencio<br>Dirección Función Datos CRC-16<br>≥ 3,5 car. ≥ 3,5 car.<br>01 ε3 00 0000 02 C4 0B<br>Datos: dirección inicial (0x0000) y cantidad de registros (0x0002). CRC enviado con el byte bajo primero.<br>Función 03 = leer holding registers · 06 = escribir un registro · 10 (hex) = escribir varios<br><!-- End of picture text -->

**_Figure 10._** _RS-485 bus with terminations and example Modbus RTU frame (read 2 registers from address 0 of slave 1)._ 

### **Summary** 

RS-485 with Modbus RTU is simple, inexpensive and reliable over long distances and in noisy environments, which is why it is still present in sensors, drives, energy meters and PLCs. It is slow, has no event detection (the master has to poll), and the configuration (speed, parity, addresses) must match on all devices. 

## **9. Dynamixel** 

Dynamixel is ROBOTIS's family of smart servo motors, widely used in educational robotics and research. Its communication protocol is proprietary and is carried over an asynchronous serial line (UART) in TTL or RS-485 versions, depending on the model. 

### **Physical layer** 

- **TTL:** a single half-duplex data wire (DATA) plus power (VDD) and ground (GND), with 3.3 or 5 V logic; this is the case for many low- and mid-range servos. 

- **RS-485:** differential pair for greater distance and robustness in the models that include it. 

- **Daisy chaining:** the servos are chained with the same cable; all share the line and each has a unique ID (0–253). ID 254 (0xFE) is the broadcast ID and addresses all of them. 

- **Speed:** configurable, by default around 57,600 baud and up to 4.5 Mbit/s on some models. 

### **Packets** 

The master (for example a PC with a U2D2 adapter or an OpenCR board) sends an instruction packet and the addressed servo replies with a status packet. If the ID is the broadcast ID, there is normally no reply. 

- **Instruction packet (protocol 2.0):** header FF FF FD 00, ID, length (2 bytes), instruction, parameters and CRC-16 (2 bytes). 

- **Status packet:** same structure with instruction 0x55, an error byte and the requested data. 

- **Protocol 1.0:** earlier version, with header FF FF and a 1-byte checksum. 

- **Main instructions:** Ping (0x01), Read (0x02), Write (0x03), Reg Write (0x04) with Action (0x05), and the group instructions Sync Read/Write and Bulk Read/Write for handling several servos in a single packet. 

- **Control table:** each servo exposes a table of registers (target position, speed, torque, temperature, etc.) in EEPROM and RAM memory; reading and writing those addresses is how it is controlled. 

Servos Dynamixel en cadena sobre un bus de 3 hilos (VDD, GND, DATA half-duplex) 



<!-- Start of picture text -->
Controlador Bus compartido: todos escuchan, solo responde el servo con el ID indicado<br>(PC + U2D2,<br>OpenCR...)<br>Servo Servo Servo ID 254<br>ID 1 ID 2 ID 3 = todos<br><!-- End of picture text -->

Paquete de instrucción (protocolo 2.0) — ejemplo: Ping al servo ID 1 

|Header|ID|Longitud|Instr.|Parámetros|CRC-16|
|---|---|---|---|---|---|
|FF FF FD 00|01|03 00|01 = Ping|(ninguno)|19 4E|



**_Figure 11._** _Dynamixel servos chained on a half-duplex bus and example instruction packet (Ping to ID 1)._ 

## **10. PROFINET** 

PROFINET is the industrial Ethernet standard of PROFIBUS & PROFINET International (PI), standardized in IEC 61158 and IEC 61784. It uses standard Ethernet and coexists on the same network with ordinary IT traffic. 

### **Device roles** 

- **IO-Controller:** normally a PLC; it controls the devices and consumes and produces the process data. 

- **IO-Device:** field device (I/O module, drive, sensor, robot). It is described by a GSDML file. 

- **IO-Supervisor:** engineering or diagnostic tool (PC or console). 

### **Communication classes** 

- **Acyclic and configuration traffic:** uses UDP/IP (DCE/RPC) for parameters, alarms and diagnostics; device discovery is done with DCP. 

- **RT (real time):** cyclic data travels directly over Ethernet layer 2 (EtherType 0x8892), with VLAN priority, bypassing IP and TCP; typical cycles of 1 to 10 ms. 

- **IRT (isochronous real time):** reserves time slots in each cycle using specialized hardware; cycles under 1 ms (down to tens of microseconds) and jitter below 1 µs. For synchronized motion applications. 

- **TSN:** the most recent versions adopt Time-Sensitive Networking to achieve determinism over standard Ethernet. 

### **RT frame structure and topologies** 

The RT frame carries the Ethernet header with a VLAN tag, the EtherType 0x8892, a FrameID that identifies the stream, the input/output data with their status bytes (IOPS/IOCS), a cycle counter, the data status and the FCS.Lines, stars, trees and rings are supported. In a line, each device includes a two-port switch; closing the line into a ring with the MRP protocol allows recovery from a cable break. 



<!-- Start of picture text -->
Red PROFINET en línea con anillo redundante (MRP)<br>IO-Supervisor (PC)<br>IO-Controller IO-Device 1 I0-Device 2 I0-Device 3<br>(switch de (switch de (switch de<br>(PLC)<br>2 puertos) 2 puertos) 2 puertos)<br>Cierre del anillo: si se corta un cable, el gestor MRP reconduce el tráfico<br>Trama PROFINET RT (tiempo real, directamente sobre Ethernet capa 2)<br>dest./orig.MAC prio. 6VLAN EtherType0x8892 FramelD E/S + IOPS/IOCSDatos cíclicos Ciclo · Estado FCS<br><!-- End of picture text -->

**_Figure 12._** _PROFINET network with a controller and devices in a line (optional MRP ring) and an RT frame over Ethernet layer 2._ 

## **11. EtherNet/IP** 

EtherNet/IP (the "IP" stands for Industrial Protocol, not Internet Protocol) is an industrial protocol managed by ODVA, widely used in Rockwell Automation / Allen-Bradley equipment. It carries the CIP (Common Industrial Protocol) over standard Ethernet with TCP/IP and UDP/IP. 

### **Communication model** 

- **CIP:** describes devices as a set of objects with attributes and services, and defines device profiles. The same CIP is also used over DeviceNet (CAN) and ControlNet. 

- **Explicit messages:** point-to-point request-and-response communication, over TCP (port 44818), to configure, read parameters or diagnose. 

- **Implicit messages (I/O):** cyclic process data over UDP (port 2222), with a producer/consumer model: one device produces data at an interval (RPI) and one or several consume it, even via multicast. 

- **Extensions:** CIP Safety (functional safety), CIP Motion (axis control) and CIP Sync (clock synchronization with IEEE 1588). 

### **Features** 

- **Physical layer:** standard 100 Mbit/s or 1 Gbit/s Ethernet, with star, line or ring (DLR) topologies. 

- **Roles:** a scanner (PLC) communicates with adapters (I/O modules, drives, robots). 

- • **Real time:** it is "soft" (not deterministic by itself) unless complemented with CIP Sync and TSN, so it is less strict than EtherCAT or PROFINET IRT. 

##### Pila de protocolos 

##### Dos tipos de mensajes 



<!-- Start of picture text -->
CIP: objetos y perfiles de dispositivo<br>Explícitos<br>Encapsulación EtherNet/IP TCP<br>Adaptador<br>Scanner<br>(E/S, variador,<br>TCP (puerto 44818) · UDP (puerto 2222) (PLC) Implícitos robot...)<br>UDP<br>IP<br>Ethernet (IEEE 802.3) Configuración y diagnóstico: explícitos (petición/respuesta).<br>Datos de proceso: implícitos (cíclicos, productor/consumidor)<br><!-- End of picture text -->

**_Figure 13._** _EtherNet/IP protocol stack and the two types of messages (explicit over TCP, implicit over UDP)._ 

### **Summary** 

EtherNet/IP stands out for its full integration with corporate TCP/IP networks and for the object-oriented model of CIP. It is a natural choice when working with Rockwell PLCs; for very precise motion control it usually needs CIP Motion or TSN networks. 

## **12. USB** 

USB (Universal Serial Bus) is the standard interface for connecting peripherals to a computer or an embedded board: cameras, serial adapters, storage, controllers, sensors and programmers. It combines data and power in a single cable. 

### **Topology and speeds** 

- **Tiered star:** a host (master) at the root and up to 127 devices connected through hubs. The host initiates all transfers; devices only respond. 

- **Speeds:** Low Speed 1.5 Mbit/s, Full Speed 12 Mbit/s, High Speed 480 Mbit/s (USB 2.0), SuperSpeed 5 Gbit/s and 10 Gbit/s (USB 3.x), 20 Gbit/s (USB 3.2 2x2) and 40 Gbit/s or 80 Gbit/s in USB4. 

- **Signal in USB 2.0:** four wires (VBUS, D+, D−, GND), with a differential signal on D+/D−, NRZI encoding and bit stuffing. USB 3.x adds two more differential pairs. 

- **Power:** 5 V and 500 mA in USB 2.0, 900 mA in USB 3.x and up to 240 W with USB Power Delivery (USB-C connector). 

### **Transfer types** 

- **Control:** configuration and commands; all enumeration uses it. 

- **Bulk:** large amounts of data with no latency guarantee (storage, printers). 

- **Interrupt:** small amounts of data with guaranteed periodic polling (keyboards, mice, controllers). 

- **Isochronous:** continuous stream with guaranteed bandwidth and no retries (audio, video). 

### **Packets and enumeration** 

Each transaction consists of up to three packets: a token sent by the host (IN, OUT or SETUP, with the device's 7-bit address and the endpoint number), a data packet (DATA0/DATA1, up to 1023 bytes in isochronous mode, with CRC16) and a handshake (ACK, NAK or STALL). Each packet begins with a SYNC field and a PID identifier. 

When a device is connected, the host enumerates it: it assigns it an address and reads its descriptors (manufacturer, product, class and endpoints). The class (HID, CDC for a virtual serial port, mass storage, UVC video, etc.) determines which driver is used. 

#### Topología en estrella por niveles (el host inicia todas las transferencias) 



<!-- Start of picture text -->
Host (PC / SBC)<br>Hub Cámara Adaptador<br>serie<br>Dispositivo Dispositivo Dispositivo<br>Una transacción: tres paquetes (host → dispositivo → host)<br>TOKEN DATA HANDSHAKE<br>PID Dir. EP PID Datos PID<br>SYNC CRC5 SYNC CRC16 SYNC<br>IN/OUT 7 bits 4 bits DATA0/1 0-1023 B ÁCK<br><!-- End of picture text -->

**_Figure 14._** _USB tiered-star topology and structure of a transaction (token, data, handshake)._ 

### **Summary** 

USB is universal, low-cost and includes power, but it is host-centric (there is no direct communication between peripherals), has a limited cable length (about 5 m in USB 2.0) and its latency is not deterministic. It is the default option for connecting cameras, adapters and debugging tools. 

## **13. Ethernet: TCP/IP and UDP** 

Ethernet (IEEE 802.3) is the most widespread wired local-area network technology. It defines how frames are transmitted between connected devices; the network and transport protocols (IP, TCP and UDP) that almost all applications use are stacked on top of it. 

### **Ethernet (link and physical layer)** 

- **Speeds:** 10 Mbit/s, 100 Mbit/s, 1 Gbit/s, 10 Gbit/s and higher, over twisted-pair cable or fiber. 

- **Topology:** switched star: each device connects to a switch with a dedicated fullduplex link, with no collisions. 

- **Frame:** preamble, destination and source MAC addresses (6 bytes each), EtherType (or VLAN tag), payload of 46 to 1500 bytes and FCS (CRC-32). 

### **IP: addressing and routing** 

IP assigns an address to each interface (32 bits in IPv4, 128 bits in IPv6) and allows packets to cross several networks through routers. It does not guarantee delivery, ordering or the absence of duplicates. 

### **TCP and UDP (transport)** 

- **TCP:** connection-oriented. It is established with a three-way handshake (SYN, SYN+ACK, ACK) and offers reliable, ordered delivery, retransmission of lost data, flow control and congestion control. Useful for the web, SSH, file transfer and commands that cannot be lost. 

- **UDP:** connectionless. Its header is only 8 bytes (source and destination ports, length and checksum) and it neither acknowledges nor reorders anything; in return it has minimal latency and supports broadcast and multicast. Suitable for video, telemetry, DNS and protocols that manage their own reliability (DDS, MAVLink over UDP). 

- **Ports:** 16-bit numbers that identify the application within a host (for example, 80 for HTTP, 502 for Modbus TCP, 1883 for MQTT). 

##### Encapsulación: cada capa añade su cabecera 



<!-- Start of picture text -->
Segmento TCP / datagrama UDP (puertos)<br>Paquete IP (dirección IP origen y destino)<br>Cab.<br>Cab. IP Cab. TCP 20 B FCS<br>Ethernet 20 B o UDP 8 B Datos de la aplicación 4 B<br>14 B<br>Trama Ethernet completa: 64-1518 bytes (carga útil de 46 a 1500 B)<br>TCP: con conexión UDP: sin conexión<br>Cliente Servidor Emisor Receptor<br>SYN<br>datagrama 1<br>SYN + ACK<br>datagrama 2<br>ACK<br>datos → confirmación sin ACK ni reintentos:<br>puede perderse<br><!-- End of picture text -->

**_Figure 15._** _Encapsulation in Ethernet (IP, TCP/UDP and data) and the difference between the TCP handshake and UDP's connectionless sending._ 

### **Summary** 

Ethernet with IP is the foundation of almost any connected system: it offers enormous bandwidth, tooling and compatibility. TCP is the choice when it matters that everything arrives; UDP when low latency matters more than reliability. On its own, standard Ethernet is not deterministic, which has given rise to the industrial variants seen earlier (EtherCAT, PROFINET, EtherNet/IP) and to TSN. 

## **14. MIPI CSI-2 and DSI** 

MIPI CSI-2 (Camera Serial Interface 2) and MIPI DSI (Display Serial Interface) are MIPI Alliance interfaces for connecting cameras and displays to a processor. They are used in phones, boards such as the Raspberry Pi or NVIDIA Jetson, and almost any SoC with video. 

### **Physical layer: D-PHY** 

- **Differential lanes:** one clock lane and one to four data lanes, each a differential pair. Transmission is unidirectional: from the sensor to the processor in CSI-2 and from the processor to the display in DSI. 

- **Two electrical modes:** high speed (low-amplitude differential signal) for data and low power (LP, 1.2 V signal) for control and idle. 

- **Speed:** from hundreds of Mbit/s to several Gbit/s per lane depending on the D-PHY version. There are also C-PHY (three wires per lane) and A-PHY (long reach for automotive). 

- **Camera control:** done over a separate channel, the CCI, which is I²C-compatible. 

### **CSI-2: packets and frames** 

- **Short packets:** mark the start and end of a frame (FS, FE) and of a line. 

- **Long packets:** carry one image line. They contain a Data ID (virtual channel + data type), a 2-byte word count, an ECC code, the pixel payload (RAW8/10/12, YUV422, RGB888…) and a 2-byte checksum. 

- **Virtual channels:** allow several cameras or streams to be multiplexed on the same link. 

- **DSI:** uses the same type of physical layer and sends commands (DCS, Display Command Set) and video to the display, in video mode (continuous stream) or command mode (with memory in the panel). 

Enlaces diferenciales unidireccionales con carriles (D-PHY) 



<!-- Start of picture text -->
CSI-2 DSI<br>CLK CLK<br>DO DO<br>Sensor de D1 Procesador D1<br>Pantalla<br>imagen D2 (SoC) D2<br>D D3<br>CCl (lC) control<br><!-- End of picture text -->

Cada carril es un par diferencial (1 reloj + 1 a 4 de datos); CSI-2: sensor → SoC, DSI: SoC → pantalla. 

Paquete largo CSl-2 y secuencia de un fotograma 



<!-- Start of picture text -->
Data ID<br>VC + tipo Word Count2 B ECC1 B Datos de píxel (RAW10, YUV422, RGB888...) Checksum2 B<br>1 B<br>FS Línea 1 Línea 2 Línea 3 Línea N FE<br><!-- End of picture text -->

**_Figure 16._** _D-PHY links for CSI-2 and DSI, a CSI-2 long packet and the sequence of a frame._ 

### **Summary** 

MIPI offers very high bandwidth with few pins and low power consumption, which is why it dominates in integrated cameras and displays. Its weak points are distance (a few tens of centimeters, except for A-PHY), the lack of standardization of each sensor's registers and the complexity of the drivers, which usually requires SoC-specific support. 

## **15. PCIe** 

PCI Express (PCIe) is the high-speed serial bus that connects the CPU to graphics cards, NVMe drives, network cards, FPGAs and accelerators. It replaced the old parallel PCI bus. 

### **Main features** 

- **Point to point:** each device has its own link to the "root complex" (the CPU) or to a PCIe switch; the topology is a tree. 

- **Lanes:** each lane consists of two differential pairs, one for transmit and one for receive (full-duplex). Links group 1, 2, 4, 8 or 16 lanes (x1 to x16). 

- **Embedded clock:** the data includes the clock information (with 8b/10b encoding up to Gen2 and 128b/130b from Gen3); there is only one shared 100 MHz reference clock. 

- **Generations:** each roughly doubles the speed of the previous one: 2.5 GT/s (Gen1), 5 (Gen2), 8 (Gen3), 16 (Gen4), 32 (Gen5), 64 (Gen6, with PAM4 modulation) and 128 GT/s (Gen7). 

### **Protocol layers** 

- **Transaction layer:** forms the TLPs (Transaction Layer Packets): memory reads and writes, configuration accesses and messages. 

- **Data link layer:** adds a sequence number and a CRC (LCRC), acknowledges each packet with ACK/NAK and manages flow control through credits. 

- **Physical layer:** serializes the data, encodes it and transmits it over the lanes; negotiates the link width (how many lanes) and speed. 

- **Enumeration:** at boot, the system walks the tree, detects the devices and assigns them address ranges through BAR registers. 



<!-- Start of picture text -->
Árbol punto a punto Capas del protocolo<br>GPU CPU / Root Complex<br>(x16) Transacción: TLP (lectura/escritura de memoria, config.)<br>x16<br>Enlace de datos: nº de secuencia, LCRC, ACK/NAK<br>Switch PCle<br>Física: carriles diferenciales, reloj embebido<br>SSD NVMe(x4) de red (x4)Tarjeta FPGA(0x) Un carril (lane) = 1 par TX + 1 par RX: full-duplex<br>Ancho de banda aproximado por carril y sentido (GB/s)<br>15.8<br>7.9<br>3.94<br>0.25 0.5 0.98 1.97<br>Gen1 Gen2 Gen3 Gen4 Gen5 Gen6 Gen7<br><!-- End of picture text -->

**_Figure 17._** _PCIe link tree, protocol layers and approximate bandwidth per lane and generation._ 

### **Summary** 

PCIe offers enormous bandwidth with very low latency (a Gen4 x4 link exceeds 7 GB/s in each direction), which makes it essential for NVMe storage, GPUs and FPGAs. It is a shortdistance internal bus, with demanding connectors and board layout, not an interface for connecting separate machines. 

## **16. DDS (ROS 2)** 

DDS (Data Distribution Service) is an Object Management Group standard for real-time data communication using publish/subscribe. It is the communications foundation of ROS 2, the most widely used robot operating system. 

### **Basic concepts** 

- **Domain (Domain ID):** isolated communication space; only participants in the same domain see each other. In ROS 2 it is chosen with the ROS_DOMAIN_ID variable. 

- **Topics:** channels with a name and data type (for example /image_raw or /cmd_vel). Publishers write to the topic and subscribers receive it, without knowing each other. 

- **No broker:** it is a decentralized architecture. Participants discover each other automatically (normally through UDP multicast) and communicate directly, so there is no central server that can fail. 

- **Data-centric:** message types are defined in a neutral language (IDL) and the system manages delivery according to the configured policies. 

### **Quality of service (QoS)** 

- **Reliability:** reliable (with acknowledgment and resending) or best effort (no guarantees, lighter). 

- **Durability:** whether a late-joining subscriber receives the last published data (transient local) or not (volatile). 

- **History and depth:** how many samples are kept per topic. 

- **Deadline, lifespan and liveliness:** maximum intervals between messages, data expiry and detection of failed participants. 

For two nodes to communicate, their QoS settings must be compatible (for example, a reliable subscriber does not receive from a best-effort publisher). 

### **Network protocol and relationship with ROS 2** 

- **RTPS:** the DDS wire protocol (Real-Time Publish-Subscribe) is normally carried over UDP, with ports derived from the Domain ID. 

- **ROS 2 layers:** user code uses the client libraries (rclcpp, rclpy) on top of rcl; the rmw layer abstracts the middleware, so the DDS implementation (Fast DDS, Cyclone DDS, Connext) can be changed without modifying the code. Recent ROS 2 versions also support alternatives such as Zenoh through rmw_zenoh. 



<!-- Start of picture text -->
Publicación/suscripción sin broker (por dominio) ROS 2 sobre DDS<br>Dominio 0<br>Tu código (rclcpp / rclpy)<br>Nodo<br>visión<br>rcl<br>Nodo<br>cámara /image_raw<br>Nodo rmw (interfaz de middleware)<br>grabación<br>publica QoS: reliability·durability·history·deadline<br>DDS (Fast DDS, Cyclone DDS...)<br>Descubrimiento automático (multicast): los nodos del<br>mismo dominio se encuentran solos.<br>RTPS sobre UDP/IP<br>Mensajes definidos en IDL, enviados en paquetes RTPS<br>(puertos UDP derivados del Domain ID).<br>Sin servidor central: no hay un único punto de fallo.<br><!-- End of picture text -->

**_Figure 18._** _DDS publish/subscribe within a domain and the ROS 2 stack on top of DDS and RTPS._ 

### **Summary** 

DDS offers flexible, low-latency, highly configurable communication, ideal for distributed systems such as robots with many processes and several computers. Its complexity (many QoS policies) and multicast discovery traffic can cause problems on Wi-Fi networks or across subnets, where the configuration has to be adjusted. 

## **17. MAVLink** 

MAVLink (Micro Air Vehicle Link) is a lightweight messaging protocol for communication between unmanned vehicles, their ground stations and onboard computers. It is the de facto standard in the PX4 and ArduPilot flight controllers, and is used by ground stations such as QGroundControl and Mission Planner. 

### **How it works** 

**Messages defined in XML:** each message type (HEARTBEAT, ATTITUDE, GPS_RAW_INT, COMMAND_LONG, MISSION_ITEM…) is described in XML files ("dialects") from which code is generated for many languages. 

**Two styles:** publish/subscribe for telemetry that is streamed continuously, and point-to-point communication with acknowledgment for commands, parameters and missions. 

**Transport:** travels over any link: UART with telemetry radios, UDP, TCP or USB. **Identification:** each system (vehicle, ground station) has a system ID and each component a component ID; the HEARTBEAT message at 1 Hz announces that a system is alive. 

### **Frame structure (MAVLink 2)** 

**STX:** start byte 0xFD (0xFE in MAVLink 1). **LEN:** payload length (0 to 255 bytes). **Incompatibility and compatibility flags:** indicate features such as message signing. **SEQ, SYSID, COMPID:** sequence number and origin of the message. **MSGID:** identifier of the message type; in MAVLink 2 it takes 3 bytes (in version 1 it was 1 byte). 

**Payload:** message fields, ordered by size; MAVLink 2 omits trailing zeros to save bandwidth. 

**Checksum:** 2-byte CRC that includes a "CRC_EXTRA" value derived from the message definition, so that two ends with different definitions reject the messages. **Signature (optional):** 13 bytes to authenticate messages. The complete frame is at most 280 bytes long. 



<!-- Start of picture text -->
Estación de tierra ↔ vehículo (enlace serie, UDP o TCP)<br><!-- End of picture text -->



<!-- Start of picture text -->
QGroundControlEstación detierra (GCS) telemetríaRadio de (PX4 / ArduPilot)Controlador devuelo de a bordoOrdenador<br>HEARTBEAT (1 Hz)· ATTITUDE·GPS_RAW_INT·COMMAND_LONG·MISSION_ITEM ...<br>Trama MAVLink 2 (longitud máxima: 280 bytes)<br>LEN FLAGSINC. COMP.FLAGS SEQ SY COMP ID MSG ID Payload (0-255 B) CRC Firma(°do)<br>1 campos del mensaje 13<br><!-- End of picture text -->

**_Figure 19._** _MAVLink link between ground station and vehicle and structure of a MAVLink 2 frame._ 

### **Summary** 

MAVLink is compact, easy to integrate and extensible, and has a huge ecosystem of tools. By default it does not encrypt messages (only an optional signature exists) and it is not suited to high-bandwidth streams such as video, which are transmitted over other channels. 

## **18. MQTT** 

MQTT (Message Queuing Telemetry Transport) is a very lightweight publish/subscribe messaging protocol, standardized by OASIS and ISO/IEC 20922. It was designed for resource-constrained devices and unreliable networks, and is one of the pillars of the IoT. 

### **Architecture** 

**Broker:** a central server (Mosquitto, EMQX, HiveMQ…) receives all messages and forwards them to interested subscribers. Publishers and subscribers never connect directly. **Hierarchical topics:** messages are published to a topic shaped like a path (for example lab/robot/state). A subscriber can use wildcards: "+" replaces one level and "#" all the following levels. 

**Transport:** over TCP (port 1883, or 8883 with TLS). 

### **Quality of service (QoS)** 

**QoS 0:** at most once; sent without acknowledgment and may be lost. 

**QoS 1:** at least once; the receiver acknowledges with PUBACK and the sender retries if it does not receive it, so duplicates may occur. 

**QoS 2:** exactly once; uses a four-message exchange (PUBLISH, PUBREC, PUBREL, PUBCOMP). 

### **Additional features** 

**Retained messages:** the broker stores the last value of a topic and delivers it to anyone who subscribes afterwards. 

**Last Will and Testament:** a message that the broker publishes automatically if a client disconnects unexpectedly. 

**Persistent sessions and keep-alive:** allow subscriptions to be recovered and failed clients to be detected. 

**Packets:** fixed header of only 2 bytes at minimum (packet type, flags and remaining length), followed by a variable header and payload. Common types: CONNECT, CONNACK, PUBLISH, SUBSCRIBE, SUBACK and PINGREQ. 

Publicación/suscripción a través de un broker, mediante temas jerárquicos 



<!-- Start of picture text -->
Sensor lab/tempPUBLISH lab/# Panel web<br>Broker<br>(Mosquitto,<br>EMQX...)<br>Robot PUBLISH Registro<br>lab/robot/estado lab/robot/+<br>Comodines: «+» = un nivel · «#» = todos los niveles siguientes<br>Niveles de calidad de servicio (QoS)<br>QoS 0: como máximo una vez QoS 1: al menos una vez QoS 2: exactamente una vez<br>PUBLISH PUBLISH PUBLISH<br>PUBACK PUBREC<br>PUBREL<br>PUBCOMP<br><!-- End of picture text -->

**_Figure 20._** _MQTT architecture with a broker, topics with wildcards and the three QoS levels._ 

### **Summary** 

MQTT is simple, efficient and decouples participants, so it is ideal for telemetry and for connecting many small devices with dashboards and cloud services. The broker is a single point of failure (unless clustered) and the protocol does not define the format of the message content, which is left to the application. 

## **19. WebSockets** 

WebSocket (RFC 6455) is a protocol that opens a bidirectional, persistent communication channel between a client, normally a browser, and a server over a single TCP connection. Unlike HTTP, the server can send data at any time without the client asking for it. 

### **Connection establishment** 

The connection starts as an HTTP/1.1 request with the headers Upgrade: websocket, Connection: Upgrade and a random key (Sec-WebSocket-Key). The server responds with the code 101 Switching Protocols and a Sec-WebSocket-Accept header calculated from that key. From that moment on, the same TCP connection stops speaking HTTP and starts exchanging WebSocket frames. 

- **URI:** ws:// (port 80 by default) and wss:// (port 443, encrypted with TLS). 

### **Frame structure** 

- **FIN:** indicates whether it is the last fragment of the message. 

- **Opcode:** frame type: 0x1 text, 0x2 binary, 0x0 continuation, 0x8 close, 0x9 ping and 0xA pong. 

- **MASK and masking key:** all frames from client to server must be masked with a 4- byte key (to avoid problems with proxies); those from the server are not. 

- **Length:** 7 bits; if it is 126, 16 more bits are added, and if it is 127, 64 bits. 

- **Payload:** the application data. 

- **Ping/pong and close:** allow checking that the connection is still alive and closing it in an orderly way. 



<!-- Start of picture text -->
Del HTTP a un canal bidireccional persistente (sobre una conexión TCP)<br>Cliente<br>Servidor<br>(navegador)<br>GET / Upgrade: websocket<br>ws:// → puerto 80<br>101 Switching Protocols wss:// → puerto 443<br>(TLS)<br>trama (texto / binario)<br>trama (sin que el cliente pregunte)<br>Usos: paneles web,<br>ping  pong rosbridge, Foxglove<br>close<br>Trama WebSocket (RFC 6455)<br>FIN RSV Opcode M Long. Long, ext. Clave de máscara Payload<br>1 3 4 1 7 0 / 16 / 64 0 / 32 datos<br><!-- End of picture text -->

**_Figure 21._** _From the HTTP handshake to the bidirectional WebSocket channel and the structure of a frame._ 

### **Summary** 

WebSocket is the usual way to bring real-time data to web pages: control panels, teleoperation or telemetry visualization (for example, rosbridge or Foxglove with ROS). It adds little overhead to TCP, but inherits its limitations: no multicast, head-of-line blocking, and reconnection left to the application. 

## **20. Wi-Fi** 

Wi-Fi is the family of IEEE 802.11 standards for wireless local-area networks (WLAN). It allows robots, computers and phones to connect to an Ethernet network without cables, using the unlicensed radio bands. 

### **Bands, standards and speeds** 

- **Bands:** 2.4 GHz (more range, more interference, only three non-overlapping 20 MHz channels: 1, 6 and 11), 5 GHz (more channels and speed) and 6 GHz (Wi-Fi 6E and 7). 

- **Generations:** 802.11b (11 Mbit/s), a/g (54 Mbit/s), n or Wi-Fi 4 (up to 600 Mbit/s), ac or Wi-Fi 5, ax or Wi-Fi 6/6E and be or Wi-Fi 7, with theoretical maximum speeds of several Gbit/s. 

- **Technologies:** OFDM modulation (and OFDMA since Wi-Fi 6), MIMO with several antennas and 20, 40, 80 or 160 MHz channels. 

### **Operation** 

- **Infrastructure mode:** an access point (AP) with a network name (SSID) connects the stations and links them to the wired network. Ad hoc mode, Wi-Fi Direct and mesh networks also exist. 

- **Medium access:** CSMA/CA; each station listens before transmitting and waits for an acknowledgment (ACK) after each frame, with optional RTS/CTS to avoid collisions caused by hidden nodes. 

- **MAC frame:** frame control, duration, up to four MAC addresses, sequence control, a body of up to 2304 bytes and FCS. 

- **Security:** WEP is obsolete; today WPA2 (AES-CCMP encryption) or, preferably, WPA3 (SAE authentication) is used. 

Modo infraestructura: un punto de acceso y varias estaciones 



<!-- Start of picture text -->
Internet / Punto de acceso Robot<br>LAN (SSID)<br>Móvil<br>Portátil<br>Acceso al medio: CSMA/CA (escuchar antes de transmitir + ACK)<br><!-- End of picture text -->

Canales de 20 MHz en 2,4 GHz: solo 1, 6 y 11 no se solapan 



<!-- Start of picture text -->
Canal 1 Canal 6 Canal 11<br>2412 MHz 2437 MHz 2462 MHz<br><!-- End of picture text -->

Bandas: 2,4 GHz · 5 GHz · 6 GHz (Wi-Fi 6E/7) 

**_Figure 22._** _Wi-Fi in infrastructure mode and 20 MHz channels in the 2.4 GHz band._ 

### **Summary** 

Wi-Fi offers high bandwidth and full compatibility with Ethernet, but its latency and reliability vary with distance, interference and the number of devices. On mobile robots, roaming between access points needs care, and critical control should not depend on it. 

## **21. Bluetooth and BLE** 

Bluetooth is a short-range wireless technology in the 2.4 GHz band. It has two modes that are incompatible with each other: Bluetooth Classic (BR/EDR), oriented toward continuous streams such as audio, and Bluetooth Low Energy (BLE), designed to transmit small amounts of data with minimal power consumption. 

### **Radio layer** 

- **Classic:** 79 channels of 1 MHz with frequency hopping (about 1600 hops per second); profiles such as SPP (serial port), A2DP (audio) and HID (keyboards and controllers). 

- **BLE:** 40 channels of 2 MHz, of which three (37, 38 and 39) are advertising channels and the other 37 are data channels with frequency hopping. Speeds of 1 and 2 Mbit/s, and a long-range "Coded" physical layer (125 or 500 kbit/s). 

- **Power consumption:** a BLE device can run for years on a coin cell because it sleeps between communication events. 

### **How BLE works** 

- **GAP (Generic Access Profile):** defines the roles and how devices discover each other and connect. A peripheral sends advertisements on channels 37–39 and a central (phone, PC) listens for them and establishes the connection. 

- **Connection:** data is exchanged in periodic events whose interval ranges from 7.5 ms to 4 s. 

- **GATT (Generic Attribute Profile):** organizes the peripheral's data into services (for example, Battery), which contain characteristics (for example, Battery Level) with a value and properties, and these can have descriptors (for example, enabling notifications). Each element is identified by a UUID. 

- **Operations:** read, write, notify (the peripheral informs the central without acknowledgment) and indicate (with acknowledgment). 

- **Data size:** the ATT MTU is 23 bytes by default (20 of useful data) and can be negotiated to larger values. 

- **Bluetooth Mesh:** allows mesh networks of many devices, useful for lighting and sensors. 



<!-- Start of picture text -->
BLE: 40 canales de 2 MHz en la banda de 2,4 GHz<br>2402 MHz 2480 MHz<br>37 38 39<br>Naranja: 3 canales de anuncio (37, 38, 39) · Azul: 37 canales de datos (con salto de frecuencia)<br>Perfil GATT del periférico Roles de conexión<br>Servicio Batería<br>(UUID)<br>Periférico Central<br>Característica<br>(valor + propiedades) Nivel = 87 % (sensor, mando) (móvil, PC)<br>Descriptor Notificaciones on/off<br>el periférico anuncia; el central conecta<br>Operaciones GATT: leer· escribir· notificar· indicar<br>Intervalo de conexión: de 7,5 ms a 4 s · PHY: 1M, 2M o Coded (largo alcance)<br><!-- End of picture text -->

**_Figure 23._** _BLE channels (advertising and data), GATT hierarchy and peripheral and central roles._ 

### **Summary** 

BLE is the natural choice for sensors, controllers and configuration from a phone thanks to its low power consumption and the fact that it is in practically all devices. Its bandwidth and range are limited (tens of meters) and it shares the 2.4 GHz band with Wi-Fi, which can cause interference. 

## **22. CRSF (Crossfire)** 

CRSF (Crossfire Serial Protocol) is the serial protocol developed by Team BlackSheep for its Crossfire radio control system, and also adopted by ExpressLRS. It carries the controller channels, telemetry and link status between the radio, the module, the receiver and the flight controller. 

### **Communication chain** 

- **Radio and TX module:** the transmitter (for example running EdgeTX) sends the channels to the transmitter module via CRSF; the module transmits them over the air (Crossfire uses 868/915 MHz; ExpressLRS, 2.4 GHz or 900 MHz). 

- **Receiver and flight controller:** the receiver delivers the data to the flight controller over a UART using CRSF and receives telemetry from it, which travels back to the radio. 

- **Serial layer:** non-inverted UART, 8N1, at about 416,666 baud in Crossfire (ExpressLRS uses a nearby value, around 420,000), with a single half-duplex wire or with two wires (TX and RX). 

### **Frame structure** 

- **Sync / address:** first byte; identifies the recipient (for example 0xC8 for the flight controller, 0xEE for the transmitter module). 

- **Length:** number of bytes that follow (type, payload and CRC). 

- **Type:** indicates the content; for example 0x16 is the RC channels, 0x14 the link statistics, 0x02 the GPS and 0x08 the battery data. 

- **Payload:** in the channels frame, 16 channels of 11 bits take up 22 bytes. 

- **CRC8:** one byte with polynomial 0xD5. The complete frame does not exceed 64 bytes. 

Cadena de radiocontrol: del mando al controlador de vuelo, con telemetría de vuelta 



<!-- Start of picture text -->
CRSF radio UART CRSF<br>Radio o x Controlador<br>(EdgeTX) (Crossfire / ELRS) Receptor de vuelo<br><!-- End of picture text -->

UART a ~416 666 baudios (ExpressLRS: ~420 000), 8N1, no invertido, bidireccional 

##### Trama CRSF (máximo 64 bytes) — ejemplo: canales RC 



<!-- Start of picture text -->
direcciónSync / Longitud Tipo Payload CRC8<br>0xC8 = FC 0x18 0x16 = canales 16 canales × 11 bits = 22 bytes poly 0xD5<br><!-- End of picture text -->

**_Figure 24._** _Radio control chain with CRSF and structure of a channels frame._ 

### **Summary** 

CRSF is bidirectional, efficient and flexible: a single link carries channels, telemetry and signal quality statistics, with very low latency. It is today the most common choice in FPV and long-range drones, compared with older unidirectional protocols such as SBUS. 

## **23. SBUS** 

SBUS (Serial Bus) is a Futaba protocol that transmits the radio control channels over a single wire from the receiver to the flight controller or to compatible servos. It replaces one wire per channel in the old PWM format. 

### **Serial layer** 

- **Inverted UART:** 100,000 baud, 8 data bits, even parity and 2 stop bits (8E2), with inverted logic (the idle level is low). 

- **Unidirectional:** it only goes from the receiver to the destination (SBUS2 adds slots for telemetry). 

- **Signal inversion:** many microcontrollers need an external inverter or a UART with hardware inversion to read it. 

- **Periodicity:** one frame roughly every 14 ms (high-speed mode: 7 ms). 

### **Frame structure (25 bytes)** 

- **Start byte:** 0x0F. 

- **Channels:** 22 bytes containing 16 channels of 11 bits each (176 bits in total). Each channel takes values from 0 to 2047; in practice, roughly 172 to 1811, equivalent to PWM pulses of 1000 to 2000 µs. 

- **Flags byte:** bit 0 = digital channel 17, bit 1 = digital channel 18, bit 2 = lost frame and bit 3 = failsafe active. 

- **End byte:** 0x00. 

Enlace unidireccional receptor → controlador (UART invertido) 



<!-- Start of picture text -->
Receptor RC (si hace falta)Inversor servos (UART RX)Controlador /<br><!-- End of picture text -->

100 000 baudios·8 bits· paridad par·2 bits de parada (8E2) ·lógica invertida 

##### Trama SBUS de 25 bytes (cada 14 ms aprox.) 



<!-- Start of picture text -->
Inicio Fin<br>16 canales × 11 bits = 176 bits<br>0x0F Flags 0x00<br>1 B 22 B 1 B 1 B<br>1 2 3 4 5 6 7 8 10 11 12 13 14 15 16<br><!-- End of picture text -->

Flags: bit 0 = canal 17 · bit 1 = canal 18 · bit 2 = trama perdida · bit 3 = failsafe Valores de canal de 0 a 2047 (típicamente 172 a 1811 ≈ 1000 a 2000 μs) 

**_Figure 25._** _SBUS link from receiver to controller and 25-byte frame with 16 channels of 11 bits._ 

### **Summary** 

SBUS is very easy to wire and is supported by almost all receivers and flight controllers. Its limitations are that it is unidirectional, low-resolution (11 bits) and uses inverted logic, which is why modern systems have moved to bidirectional protocols such as CRSF. 

## **24. LoRa and LoRaWAN** 

LoRa (Long Range) is a radio modulation technique developed by Semtech for long-range, very low-power links. LoRaWAN is the network protocol built on top of it, maintained by the LoRa Alliance. They are two distinct layers: LoRa is the physical layer and LoRaWAN is the medium access and network layer. 

### **LoRa (physical layer)** 

- **CSS modulation:** chirp spread spectrum. Each symbol is a frequency sweep (chirp) whose starting point encodes the bits; it is very robust against noise and allows signals to be received below the noise level. 

- **Unlicensed sub-GHz bands:** 868 MHz in Europe, 915 MHz in the Americas and 433 MHz in some regions; in Europe, duty-cycle limits apply (typically 1% of the time). 

- • **Parameters:** bandwidth of 125, 250 or 500 kHz, spreading factor SF7 to SF12 and coding rate 4/5 to 4/8. 

- **Range/speed trade-off:** a higher SF gives more range and sensitivity, but reduces speed and lengthens the time on air. Speeds range from about 0.3 kbit/s to a few tens of kbit/s, with ranges of several kilometers in cities and over ten in open country. 

### **LoRaWAN (network)** 

- **Star of stars:** end devices send their messages by radio and they are received by one or several gateways, which forward them over IP to a network server; the network server delivers them to the application server. 

- **Device classes:** class A opens two short receive windows after each transmission (lowest consumption), class B adds scheduled windows and class C listens almost continuously. 

- **ADR:** automatic data-rate adaptation according to link quality. 

- **Security:** end-to-end AES-128 encryption for application and network data. 

- **Message size:** from a few tens to just over 200 bytes, depending on the region and the spreading factor. 

###### LoRaWAN: estrella de estrellas 



<!-- Start of picture text -->
radio LoRa<br>Pasarela<br>Sensor (gateway)<br>Servidor de Servidor de<br>Pasarela red aplicación<br>Robot (gateway)<br>IP / backhaul<br>Nodo<br>Chirp: barrido de frecuencia Factor de dispersión (SF)<br>SF7 SF8 SF9 SF10 SF11 SF12<br>f<br>más alcance· menos velocidad · más tiempo en el aire<br><!-- End of picture text -->



<!-- Start of picture text -->
Chirp: barrido de frecuencia<br><!-- End of picture text -->

tiempo → (cada símbolo: mismo barrido, distinto punto de partida) 

**_Figure 26._** _LoRaWAN architecture, LoRa chirps and the relationship between spreading factor, range and speed._ 

### **Summary** 

LoRa enables links of several kilometers with batteries that last for years, ideal for remote telemetry, agriculture and scattered sensors. It is not suitable for high-speed data or low latency, and duty-cycle limits restrict how much each device can transmit. 

## **25. Overall comparison of the additional protocols** 

|**Protocol**|**Category**|**Typical speed**|**Topology**|**Typical use**|
|---|---|---|---|---|
|**CAN / CAN FD**|Fieldbus|1 Mbit/s; FD: 5–8<br>Mbit/s in data phase|Multi-master bus|Automotive, robotics,<br>batteries|
|**EtherCAT**|Industrial<br>Ethernet|100 Mbit/s; cycles <<br>100 µs|Line, tree or ring|Servos, CNC, robots|
|**RS-485 / Modbus**|Physical layer +<br>application|Up to 10 Mbit/s (short);<br>typ. 9.6–115.2 kbit/s|Multipoint bus|Sensors, drives, PLCs|
|**Dynamixel**|Proprietary half-<br>duplex serial|57.6 kbit/s to 4.5 Mbit/s|Chain / bus|Robotics servos|
|**PROFINET**|Industrial<br>Ethernet|100 Mbit/s–1 Gbit/s;<br>RT ~ms, IRT < 1 ms|Line, star or ring|Factory automation|
|**EtherNet/IP**|Industrial<br>Ethernet (CIP)|100 Mbit/s–1 Gbit/s|Star, line or ring|Rockwell PLCs, I/O|
|**USB**|Peripheral<br>interface|12 Mbit/s to 40 Gbit/s<br>or more|Tiered star|Cameras, adapters,<br>debugging|
|**Ethernet (TCP/IP,**<br>**UDP)**|Local network|10 Mbit/s to 10 Gbit/s<br>or more|Switched star|Almost everything:<br>sensors, video, ROS|
|**MIPI CSI-2 / DSI**|Imaging interface|Several Gbit/s per lane|Point to point|Cameras and displays on<br>SoCs|
|**PCIe**|High-speed<br>internal bus|2.5 to 128 GT/s per<br>lane|Point-to-point tree|GPU, NVMe, FPGA|
|**DDS (ROS 2)**|Middleware|Depends on the<br>network (UDP)|Brokerless pub/sub|ROS 2, distributed<br>systems|
|**MAVLink**|Drone messaging|Depends on the link<br>(serial, UDP)|Point to point /<br>network of systems|Drones and autonomous<br>vehicles|
|**MQTT**|IoT messaging|Depends on the<br>network (TCP)|Star with broker|Telemetry, IoT|
|**WebSockets**|Bidirectional web<br>channel|Depends on the<br>network (TCP)|Client–server|Web dashboards,<br>rosbridge|
|**Wi-Fi**|Wireless (WLAN)|11 Mbit/s to several<br>Gbit/s|Star (access point)|Local networks, video|
|**Bluetooth / BLE**|Wireless (WPAN)|BLE: 1–2 Mbit/s|Point to point, star,<br>mesh|Sensors, controllers,<br>phone|
|**CRSF**|Serial RC link|~416 kbaud|Receiver ↔<br>controller|Drone radio control|
|**SBUS**|Serial RC link|100 kbaud|Receiver →<br>controller|Radio control, servos|
|**LoRa / LoRaWAN**|Long-range<br>wireless|~0.3 to tens of kbit/s|Star of stars|Remote telemetry, IoT|



**How to choose:** for synchronized motion across many axes, EtherCAT or PROFINET IRT; for simple, robust field networks, CAN or RS-485/Modbus; for robotics servos, Dynamixel; for connecting peripherals and cameras, USB or MIPI CSI-2; for distributed robot systems, 

DDS over Ethernet; for telemetry and cloud, MQTT or WebSockets; and for wireless links, Wi-Fi (bandwidth), BLE (low power) or LoRa (long range). 

## **Note on sources** 

Part I follows the chapter index of the video (parallel and serial transmission, UART, I2C and SPI up to the section on SCLK). The transcript could not be accessed, so the details of each section have been filled in with general technical knowledge and may differ in figures or nuances from what the author explains. The index provided to me ends at the section on SCLK; if the video continues with further content, it is not reflected here. Part II does not come from the video: it was written from general technical knowledge about each protocol, and the figures (speeds, ranges, sizes) are typical values that vary by version, manufacturer and implementation; they should be checked against the specification or datasheet before designing. The diagrams are generic illustrations created for this document; they do not reproduce the images from the video. 

