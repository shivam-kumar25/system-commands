# System Commands

---

## Virtual Machine

A **Virtual Machine (VM)** is a software-based computer system that behaves like a real physical computer. It provides a complete computing environment with virtual hardware resources such as CPU, memory, storage, network interfaces, and other devices, even though these resources are actually derived from an underlying physical machine.

### Hypervisor

A **hypervisor** is software (or sometimes firmware/hardware-assisted software) that creates and manages **virtual machines (VMs)**. It acts as a layer between the physical hardware and the virtual machines, allowing multiple operating systems to run on a single physical machine.

Without a hypervisor, one physical computer normally runs one operating system directly on hardware. With a hypervisor, that same hardware can be divided into multiple isolated virtual environments.


#### Types of Hypervisors

There are two main types of hypervisors:

- Type 1 Hypervisor
- Type 2 Hypervisor

##### Type 1 Hypervisor

Type 1 hypervisors, also known as **bare-metal hypervisors**, run directly on the physical hardware of the host machine. They do not require a host operating system, which allows them to be more efficient and provide better performance for virtual machines.

Structure:

```text

Hardware
↓
Hypervisor
↓
Virtual Machines

```

> There is no host operating system.

Advantages:

- High performance
- Better security
- Used in data centers and cloud environments

> Example: Cloud providers like [Amazon Web Services](https://aws.amazon.com?utm_source=chatgpt.com) heavily use hypervisor technology.

##### Type 2 Hypervisor

Type 2 hypervisors, also known as **hosted hypervisors**, run on a host operating system. They are more common and are used in the cloud environment.

Structure:

```text

Hardware
↓
Host Operating System
↓
Hypervisor
↓
Virtual Machines

```

Examples:

- Oracle VirtualBox
- VMware Workstation

```text
Your ASUS laptop runs Windows.  →  You install VirtualBox.  →  Inside VirtualBox, you run Ubuntu.
```

Advantages:

- Easy to install
- Good for learning/testing
- Great for developers and students

Disadvantages:

- Slower than Type 1
- Extra overhead due to host OS
- Limited security

