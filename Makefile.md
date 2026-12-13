
```Makefile
CC = arm-none-eabi-gcc
LD = arm-none-eabi-ld
OBJCOPY = arm-none-eabi-objcopy
TARGET = led
BUILD_DIR = build

SRC_DIR = src
INC_DIR = include
CFLAGS = $(patsubst %,-I%,$(INC_DIR))
INCLUDES = $(foreach dir,$(INC_DIR),$(wildcard $(dir)/*.h))
SOURCES_C = $(wildcard $(SRC_DIR)/*.c)
SOURCES_S = $(wildcard $(SRC_DIR)/*.s)
OBJS =  $(patsubst $(SRC_DIR)/%.c,$(BUILD_DIR)/%.o,$(notdir $(SOURCES_C)))
OBJS += $(patsubst $(SRC_DIR)/%.s,$(BUILD_DIR)/%.o,$(notdir $(SOURCES_S)))
${BUILD_DIR}/%.o: ${SRC_DIR}/%.c ${INCLUDES} | creat_build
    ${CC} -c $< ${CFLAGS} -o $@
${BUILD_DIR}/%.o: ${SRC_DIR}/%.s | creat_build
    ${CC} -c $< ${CFLAGS} -o $@
${BUILD_DIR}/${TARGET}.bin: ${OBJS}
    ${LD} -T script.ld -o ${BUILD_DIR}/${TARGET}.elf $^
    ${OBJCOPY} -O binary ${BUILD_DIR}/${TARGET}.elf $@
.PHONY: clean creat_build
creat_build:
    mkdir -p ${BUILD_DIR}
clean:
    rm -rf build
```