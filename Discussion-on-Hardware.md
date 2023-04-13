# Introduction
This section of the Wiki aims to provide information on the hardware which can be used when working on edge AI. We will also discuss some of the factors that may influence the decision on the hardware a developer may choose to use. 

The end-device, or edge device, which is our main focus, would end to have an architecture similar to that presented below:

<p align="center">
<img src = "https://user-images.githubusercontent.com/11619696/231603486-c3a9f3b0-fdd5-4e8a-8b9d-50c3f085288c.png"/>
</p>

We can see from this image that the processor is at the centre of the who system. This is the element that runs the various applications and also runs the algorithms. Depending on the device, the processor may have what are called co-processors. A co-processor is typically an extra bit of hardware that is there to carry out specific tasks. These can be known as accelerators. One such accelerator would be a floating-point unit (FPU), which is a hardware element designed to carry out floating point arithmetic. Other common accelerator blocks which could be useful in an Edge-AI environment would be digital signal processing blocks and linear algebra blocks [1].

We have discussed a number of times how an MCU is a contained device. This presents a number of challenges when developers look to implement ML at the edge. One of the biggest hurdles facing developers is the reduced memory capacity of a constrained device, relative to, for example, a cloud solution.

Typically, a model could have to store information on various weights and biases, as well as data points and so on. Storing this information can take up large amounts of memory. This puts a particular onus on developers to reduce the memory resources required by the constrained device, while still ensuring the system can preform as expected. An MCU can have various types of memory, including Flash, EEPROM, SRAM, and DRAM. Each type of memory will have various pros and cons associated with it. The most obvious is how fast the system can carry out read and write requests. Some memory may also be volatile in nature, which means that it will lose the data stored in it if the system loses power. Another thing which will help with constrained memory will be model compression.      

Another import

# Sources
[1] D. Situnayake and J. Plunkett, AI at the Edge, O'Reilly Media, Inc., 2023.     