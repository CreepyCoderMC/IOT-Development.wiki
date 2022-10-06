# Choosing the correct IoT device

## Introduction 

IoT devices can be a microcontroller or a microprocessor. We often associate the terms microprocessor and microcontroller with one another, and sometimes even use them interchangeably. However, those who really understand these two chips know that there are some clear distinctions, in spite of some shared characteristics. A microcontroller is like a miniaturized computer on a single chip. All the elements of a computer, such as CPU, memory, timers, and registers, are tightly integrated with each other. A microprocessor, on the other hand, is just the computing element in a computer. All the other hardware necessary for a device to function is attached externally. The lines between these two components do overlap sometimes, but mostly they’re used in different ways, and once you understand the features of each, you’ll never confuse them again.

The microprocessor is the computing element of a system. It takes a set of instructions stored in memory, executes it, and delivers the resulting outputs to peripheral or external devices. In other words, microprocessors just do the computing; they’re not responsible for any other operations you might associate with computers, including data transfer, data storage, visual output, audio output, and so on. 

**Microprocessors comprise three major elements:**

* **Arithmetic and logic unit (ALU)**: The ALU works out arithmetical operations like addition, multiplication, division, and subtraction. It also handles logical operations like “or”, “nor”, “and”, and so on. The ALU is where the nitty-gritty bits and bytes computing occurs.
* **Register array**: The register array is used to store any temporary data that’s required by the ALU. In a way, the register array acts as close and fast-action flash memory for the ALU.
* **Control unit**: Last, the control unit directs the flow of data in and out of the microprocessor as well as timing and control signals required by the elements within it.

These elements form the core of a microprocessor. However, the microprocessor by itself is of no use. It needs to be connected with external memory and other peripherals in order to do anything. So meaning the physical development of an IoT device using a microprocess will be more complicated than a microcontrollers. But there are sometimes development boards available with some peripherals one can use.

The core of how a microcontroller works is similar to a microprocessor. After all, a microcontroller contains a microprocessor at its heart. The major difference lies in the architecture and the additional components that are present.

**Microcontrollers contain elements that interface with each other for the proper functioning of a device:**

* **Microprocessor**: We refer to the microprocessor that forms part of the microcontroller as the CPU of the system. This is where the computing takes place. However, even though the working remains the same, these microprocessing units are far inferior to the standalone microprocessors we’ve so far referred to.
* **Memory**: A microcontroller’s memory comprises program memory and data memory. The ROM is where the program is stored as instruction sets. RAM is the memory that’s used for storing any variables when the CPU is operational.
* **Timers & counters**: Timers and counters are used for all the clocking operations in the microcontroller. This includes functions such as pulse-width modulation, clock control, and frequency measurements.
* **Converters**: Analog-to-digital converters and digital-to-analog converters are used for converting the input and output signals in the microcontroller, respectively.

