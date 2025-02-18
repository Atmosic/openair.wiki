**Objective:** To provide precise simple build/load instructions in a Linux (Bash) variable environment using the "peripheral" application

**Wireless SoC:** ATMx2xx

**OS Dependency:** Linux (Bash)

Environment Variables:

export ZEPHYR_TOOLCHAIN_VARIANT=zephyr
export ZEPHYR_SDK_INSTALL_DIR=/home/user/zephyr-sdk-0.16.8
export APP=zephyr/samples/bluetooth/peripheral
export APP_NAME=peripheral
export MCUBOOT=bootloader/mcuboot/boot/zephyr
export BOARD=ATMEVK-M3202-02
export DEVICE_ID=ATRDI2180



**Building the Bootloader:**

`west build -p -s ${MCUBOOT} -b ${BOARD} -d build/${BOARD}/${MCUBOOT}`

**Building the Application:**

`west build -p -s ${APP} -b ${BOARD} -d build/${BOARD}/${APP} -- -DCONFIG_BOOTLOADER_MCUBOOT=y '-DCONFIG_MCUBOOT_SIGNATURE_KEY_FILE="bootloader/mcuboot/root-rsa-2048.pem"'`

**Flashing the Bootloader:**

`west flash --build-dir build/${BOARD}/${MCUBOOT} --device=${DEVICE_ID} --verify --noreset`

**Flashing the Application:**

`west flash --build-dir build/${BOARD}/${APP} --device=${DEVICE_ID} --verify`

![image](https://github.com/user-attachments/assets/42ac7987-8284-489f-bc28-22b348686cbc)
