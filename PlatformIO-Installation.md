**This wiki page outlines the steps for adding support for the Drogue CAN-BPWRD development board to PlatformIO.**

[PlatformIO](https://platformio.org/)

***
# Contents
> Section 1 - installing platformio, stm32 platform and the arduino framework

> Section 2 - Adding PlatformIO support for the Drogue board.

> Section 3 - Test and Varify the install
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

> In order to add support for this development board, we need to add and modify a few files in the PlatformIO core directory [1](https://docs.platformio.org/en/stable/platforms/creating_board.html#), [2](https://github.com/stm32duino/Arduino_Core_STM32/wiki/Add-a-new-variant-%28board%29). Each of the required files are provided in this Github Repo under the [PlatformIO_Install](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/tree/main/PlatformIO_Arduino/PlatformIO_Install) folder.

> All of the following changes will occur in the [PlatformIO core_dir](https://docs.platformio.org/en/stable/projectconf/sections/platformio/options/directory/core_dir.html#projectconf-pio-core-dir). 

> On Windows this path may look like `C:\Users\[USERNAME]\.platformio`

### 2.1 Adding the board to the ST STM32 platform.

> In the PlatformIO core directory, navigate to `/platforms/ststm32/boards`. This folder contains JSON files outlining specifications and details for different boards. 

> The JSON file for the Drogue CAN-BPWRD board can be found in the ['PlatofmIO_Install/ststm32_platform_files'](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/tree/main/PlatformIO_Arduino/PlatformIO_Install/ststm32_platfrom_files) folder in this repo, named `drogue_can_bpwrd_g491cc.json`. 

> Copy the `drogue_can_bpwrd_g491cc.json` JSON file into the `/platforms/ststm32/boards` folder.

![image](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/assets/33493680/b8f822fe-83cd-434b-8775-ea48a8226087)


### 2.2 Adding the board to the stm32-arduino framework

#### 2.2.1 Adding Variant Files

> In the PlatformIO core directory, navigate to `/packages/framework-arduinoststm32/variants/STM32G4xx/G491C(C-E)U_G4A1CEU`. This folder contains informaiton specific to boards using the STM32G491C series MCU's.

> The files found in [`PlatformIO_Install/arduino_framework_files/variants`](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/tree/main/PlatformIO_Arduino/PlatformIO_Install/arduino_framework_files/variants) should all be copied into this folder.

![image](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/assets/33493680/6d77e3c7-0c62-4c5a-906e-df40eb1e47fe)

---
#### 2.2.2 Edit CMakeLists.txt - REMOVE THIS

> In the same directory, the newly added CPP file `variant_DROGUE_CAN_BPWRD_G491CC.cpp`, must be added to the CMakeLists.txt file:

![image](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/assets/33493680/8c440515-b3e1-4409-8dab-917a4c25e524)
---

#### 2.2.3 Add entry to boards.txt declaration

> In the PlatformIO core directory, navigate to `/packages/framework-arduinoststm32/boards.txt`. This file contains the declaration for all of the boards in the arduino framework.

> using a search function find the section for `Generic G4`

![image](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/assets/33493680/5e8a0f42-9e7b-4375-b728-f26f4cbb57f5)

> Copy the contents of the `board-entry.txt` file found in the [PlatformIO_Install/arduino_framework_files](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/tree/main/PlatformIO_Arduino/PlatformIO_Install/arduino_framework_files) folder of this repo and paste it into the `boards.txt` file just before the first generic board entry:

![image](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/assets/33493680/6d48be96-b9e8-42ce-b8f1-46e164292466)

> Save and close the `boards.txt` file

---

### 2.3 Add the board to the PlatofrmIO core

> In the PlatformIO core directory, create a new directory named `boards`

![image](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/assets/33493680/d8059668-5c64-4670-9861-402293b2cc92)

> Into this directory, copy the `drogue_can_bpwrd_g491cc.json` file found in the['PlatofmIO_Install/ststm32_platform_files'](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/tree/main/PlatformIO_Arduino/PlatformIO_Install/ststm32_platfrom_files) folder in this repo. 

---

### 2.4 Edit the default HSE clock speed

> In the PlatformIO core directory, navigate to `packages/framework-arduinoststm32/system/STM32G4XX` and open the file name `stm32g4xx_hal_conf_default.h`

> Find the line which reads `#define HSE_VALUE` and set the value in brackets to `8000000UL`. This lets the framework know that the Drogue CAN-BPWRD board has an 8MHz external oscillator instead of a 24MHz one. Without this change the board would run at 1/3 the target speed.

![image](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/assets/33493680/2fd96c26-b9c7-4075-8b80-014ea8f736de)

---


# 3.0 Testing

> Once section 2 is complete, the Drogue CAN-BPWRD board should be available when creating a new project:

![image](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/assets/33493680/bf8b711d-aa45-4b99-8407-ce760def76b9)

> This will generate a project with some basic arduino code. Test building by clicking the tick at the bottom of the screen:

![image](https://github.com/Drogue-Systems/CAN-BPWRD_CYPHAL/assets/33493680/38c42282-bf25-4769-a76d-89f6d2701d2c)
