## POCL Device Layer Implementation
The POCL Device layer should includes the following functionalities: querying devices, managing memories, data transfers and generation of machine codes. 

In this context,  we refer device layer as *[basic device](https://github.com/abisheksethu/opencl-implementation/blob/master/pocl-0.11/lib/CL/devices/basic/basic.c)*.

### *Device Query:*
The host app requires the available number of devices and its device pointer for further OpenCL API calls. The Initialization function for *[devices](https://github.com/abisheksethu/opencl-implementation/blob/master/pocl-0.11/lib/CL/devices/devices.c)* counts the number of available devices using *[pocl_basic_probe()](https://github.com/abisheksethu/opencl-implementation/blob/master/pocl-0.11/lib/CL/devices/basic/basic.c)* function in the device layer implementation.

By default, A device availability is probed through the environmental variable. From user space, we can export the available device using POCL_DEVICES with device name. When the probe function of a respective device type matches with the available env device name, then the devices is accounted.

We can also include multiple accelerators for a particular device type by introducing a sysfs interface to probe from device layer. 

### *Memory Management:*
