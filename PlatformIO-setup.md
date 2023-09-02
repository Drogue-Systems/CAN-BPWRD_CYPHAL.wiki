**This wiki page outlines the steps for adding support for the Drogue CAN-BPWRD development board to PlatformIO.**

***
# Contents
> Section 1 - installing platformio, stm32 platform and the arduino framework

> Section 2 - Adding PlatformIO support for the Drogue board.
***

# 1.0 Installing PatformIO and the ST STM32 platform.

### 1.1 Install PlatformIO extension

> [PlatformIO](https://platformio.org/) can be installed as an extension to VSCode in the extensions tab.

![image](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/assets/33493680/7a89f395-7e7a-42e7-9a07-26595d1dbb28)

### 1.2 Intsall ST STM32 platform

> Once installed, PlatformIO can be opened, and we can navigate to the Platforms menu, open the embedded tab and search for stm32:

![image](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/assets/33493680/845a692e-7800-48bb-ba8b-b6671111e538)

> Click on the ST STM32 option and install it, this may take some time.

### 1.3 Force PlatformIO to download the stm32-arduino framework

> Next, we have to make a project in order to force PlatformIO to install the arduino stm32 framework - this project can be deleted as soon as it's created.

![image](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/assets/33493680/05688294-f6a6-4d0e-b6e8-3fdcb7b58b5a)

> in the project wizard, choose any name you like and set the board to any STM32 board, set the framework to arduino and click finish. This may take some time as it will download the arduino-stm32 framework. Once this is complete the project can be deleted.

> You may notice at this point that the Drogue CAN-BPWRD (or any STM32G491CC) board is not an option here. For now this isn't a problem, and the steps in section 2 will show how to add it.

![image](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/assets/33493680/d374b44d-ef1f-49fc-b621-7843e7343c87)

---

# 2.0 Adding PlatformIO support for the Drogue board.

> In order to add support for this development board, we need to [add and modify a few files in the PlatformIO core directory](https://docs.platformio.org/en/stable/platforms/creating_board.html#) (core_dir). Each of the required files are provided in this Github Repo under the [PlatformIO_Install](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/tree/main/PlatformIO_Install) folder.

> All of the following changes will occur in the [PlatformIO core_dir](https://docs.platformio.org/en/stable/projectconf/sections/platformio/options/directory/core_dir.html#projectconf-pio-core-dir). 

> On Windows this path may look like `C:\Users\[USERNAME]\.platformio`

### 2.1 Adding the board to the ST STM32 platform.

> In the PlatformIO core directory, navigate to `/platforms/ststm32/boards`. In this folder there will be several JSON files outlining specifications and details for different boards. 

![image](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/assets/33493680/99afb023-27cf-4705-8253-eb7a4338253d)


> In this Github repo in the folder [PlatofmIO_Install/ststm32_platform_files](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/tree/main/PlatformIO_Install/ststm32_platform_files) folder, a file name `drogue_can_bpwrd_g491cc.json` can be found. 

> Copy the `drogue_can_bpwrd_g491cc.json` JSON file into the `/platforms/ststm32/boards` directory.



