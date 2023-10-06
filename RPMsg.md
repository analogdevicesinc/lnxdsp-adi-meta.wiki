# !!!UNDER CONSTUCTION!!!
# What is RPMsg?
RPMsg is a communication protocol for heterogeneous inter-processor communication. These processors are often on the same SoC but isolated from each other via software (for instance, a board may boot up Linux with an arm processor while additional microcontrollers (remote processors) run an RTOS or some bare-metal application). 

This page aims to establish a how-to guide for enabling and testing RPMsg while elaborating on software concepts in use to provide a deeper understanding of its inner workings. Please note that this is by no means a definitive guide on any RPMsg implementation (eg Linux, OpenAMP, RPMsgLite, etc) and for a deeper understanding, it is encouraged to go through the respective project's dedicated documentation.

## RPMsg Working
We now consider one of our DSP offerings as an example: the [ADSP-SC598](https://www.analog.com/en/products/adsp-sc598.html). This board contains 2 SHARC+ processing cores and 1 Arm Cortex A55, where the Arm processor is used to run Linux and is isolated, via software, from both the SHARC+ cores. All processors however share the memory provided to the system (L2 and L3). 

In this scenario, we will aim to establish communication between a SHARC+ core and the cortex-A55. Both sides will require clients to handle RPMsg related activity. For the arm processor, since it is running Linux, the kernel includes support for RPMsg via a [dedicated driver](https://docs.kernel.org/staging/rpmsg.html). 

The latter, however, is currently assumed to be running bare-metal applications/RTOS only. Due to this, a lightweight, bare-metal library called [rpmsg-lite](https://github.com/analogdevicesinc/rpmsg-lite.git) is utilized. It implements a subset of features from Linux's RPMsg implementation to allow devices such as small MCUs to utilize this framework.

Although RPMsg-based communication is possible between any combination of processors (ARM-SHARC/SHARC-SHARC), the following is discussed with respect to ARM-SHARC interactions.

### Fundamental workings
 
The communication takes place via shared memory, and hence, these processors share and know certain regions in the common memory space to search for the relevant data structures. Depending on which processor gets access to the memory first, it will assume the role of the "main" processor, while the other assumes the role of the "sub" processor. The main processor populates the MCAPI region with relevant data structures indicating its presence as well as establishes the memory regions to be used for the inter-processor communication. Once the "sub" boots up, it discovers the MCAPI region has already been populated, parses the data structures and sets a flag in the region to indicate that it is ready to establish communication.

We now assume that the role of the main processor was assumed by the arm chip. Now, when the arm processor needs to communicate to the SHARC core, it will  have to go through the following steps and establish a channel:
- Establish an RPMsg endpoint
- Announce its presence to the remote processor (sends the source address and endpoint name)
- Remote processor then establishes its own endpoint and a channel using the metadata obtained from the announcement
It should be noted that a channel is a software concept and hence, a single device can have multiple channels. Each channel is tied to endpoints, which are then tied to particular function callbacks. 

![image](https://github.com/analogdevicesinc/lnxdsp-adi-meta/assets/141642367/e9c59e52-b855-42d0-80d3-f102c25ec146)

When the ARM processor wants to communicate via the abovementioned channel, it populates the shared memory region associated with the channel and triggers and interrupt on the SHARC+ core via the TRU, notifying it about the change made. The SHARC+ core can now update its values and process the new changes accordingly.

### RPMsg and Linux
 