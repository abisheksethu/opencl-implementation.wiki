The POCL Device layer should includes the following functionalities: querying devices, managing memories, data transfers and generation of machine codes. 

In this context,  we refer device layer as *[basic device](https://github.com/abisheksethu/opencl-implementation/blob/master/pocl-0.11/lib/CL/devices/basic/basic.c)*, which is a CPU device layer implementation. This basic device can be customized to create support for new OpenCL standard device.

### *Device Query:*
The host app requires the available number of devices and its device pointer for further OpenCL API calls. The *[Initialization function](https://github.com/abisheksethu/opencl-implementation/blob/master/pocl-0.11/lib/CL/devices/devices.c)* for all device types counts the number of available devices using *[pocl_basic_probe()](https://github.com/abisheksethu/opencl-implementation/blob/master/pocl-0.11/lib/CL/devices/basic/basic.c)* function in the device layer implementation.

By default, A device availability is probed through the environmental variable. From user space, we can export the available device using POCL_DEVICES with device name. When the probe function of a respective device type matches with the available env device name, then the devices are accounted.

We can also include multiple accelerators for a particular device type by introducing a sysfs interface, which can be probed from device layer. 

### *Memory Management:*
Using clCreateBuffer OpenCL API, read and write mode memory objects can be created for a given size. The current implementation of device layer creates memory objects in host, defined in *[pocl_basic_alloc_mem_obj](https://github.com/abisheksethu/opencl-implementation/blob/master/pocl-0.11/lib/CL/devices/basic/basic.c)*.

To create memory object for a accelerator device, pocl_basic_alloc_mem_obj should assign the memory object's mem_ptr as a allocated memory address in the device. These memory objects are used to write and read data in device. The memory management for a new device is dependent on device's memory organisation.

### *Data Transfer:*
Data transfers are initiated by clEnqueueReadBuffer and clEnqueueWriteBuffer OpenCL APIs. These APIs push the read/write operations to command queue. pocl_basic_read and pocl_basic_write has device level definition in device layer. 

In this repository, We use xillybus project for data transfer between PS(Processing System) to PL(Programmable Logic).

### *Code Generation:*
The conversion of kernel source code into machine code consists of the following steps.

* POCL parses the kernel descriptions into LLVM IR using OpenCL C Frontend. This action is invoked inside *[clBuildProgram.c](https://github.com/abisheksethu/opencl-implementation/blob/master/pocl-0.11/lib/CL/clBuildProgram.c)*. The output representation is a description for single work item. 
* Based on the targets (SPMD or not), single-work items needs to be converted to work-group function using *[clEnqueueNDRangeKernel](https://github.com/abisheksethu/opencl-implementation/blob/master/pocl-0.11/lib/CL/clEnqueueNDRangeKernel.c)*.
* LLVM IR is converted into machine code from device layer using *[llvm_codegen](https://github.com/abisheksethu/opencl-implementation/blob/master/pocl-0.11/lib/CL/devices/common.c)*. llvm_codegen uses the pocl's LLVM APIs to convert work group functions into native machine code. The LLVM API calls can be found in *[pocl_llvm_api.c](https://github.com/abisheksethu/opencl-implementation/blob/master/pocl-0.11/lib/CL/pocl_llvm_api.cc)*. 
* Allocating memory for kernel in device and writing machine code into device are defined inside *[pocl_basic_run](https://github.com/abisheksethu/opencl-implementation/blob/master/pocl-0.11/lib/CL/devices/basic/basic.c)*.

To support code generation for a new device, we can reuse the OpenCL C Frontend to generate LLVM IR and the device's LLVM backend has to be integrated to llvm_codegen for machine code generation.
