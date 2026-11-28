# Set the minimum version of CMake that can be used
cmake_minimum_required(VERSION 3.20)

# Enable compile command to ease indexing with e.g. clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS TRUE)
set(CMAKE_C_COMPILER_FORCED TRUE)
set(CMAKE_CXX_COMPILER_FORCED TRUE)

# Set target definition variables required by the toolchain file
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/target.cmake)

# Set the toolchain file for cross-compilation
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/gcc-arm-none-eabi.cmake)

# Project definition
project(salamander)

# Enable CMake support for ASM and C/CPP languages
enable_language(C CXX ASM)

# Create an executable object type
add_executable(${PROJECT_NAME})

# Include additional CMake files for flags, components, and files
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/flags.cmake)
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/components.cmake)
include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/files.cmake)

# STM32F4 drivers (git submodules in Drivers/)
set(DRIVERS_DIR ${CMAKE_CURRENT_SOURCE_DIR}/Drivers)
set(LL_DIR      ${DRIVERS_DIR}/stm32f4xx-hal-driver)

# All LL modules except the ones that depend on HAL (FMC/FSMC/SDMMC/USB)
file(GLOB LL_SOURCES CONFIGURE_DEPENDS ${LL_DIR}/Src/stm32f4xx_ll_*.c)
list(FILTER LL_SOURCES EXCLUDE REGEX "stm32f4xx_ll_(fmc|fsmc|sdmmc|usb)\\.c$")

# Add sources to executable/library
target_sources(${PROJECT_NAME} PRIVATE
  # User defined sources
  ${DRIVERS_DIR}/cmsis-device-f4/Source/Templates/system_stm32f4xx.c
  ${LL_SOURCES}
)

# Add include directories
target_include_directories(${PROJECT_NAME} SYSTEM PRIVATE
  # User defined include directories
  ${LL_DIR}/Inc
  ${DRIVERS_DIR}/cmsis-device-f4/Include
  ${DRIVERS_DIR}/cmsis-core/CMSIS/Core/Include
)

# Compiler options
target_compile_options(${PROJECT_NAME} PRIVATE
  # User defined compiler options
)

# Add additional defined symbols
target_compile_definitions(${PROJECT_NAME} PRIVATE
  # Add additional defined symbols here
  STM32F446xx            # selects the device header in stm32f4xx.h
  USE_FULL_LL_DRIVER     # enables LL init functions (LL_xxx_Init, ...)
  HSE_VALUE=8000000U     # 8 MHz HSE (ST-LINK MCO on Nucleo-F446RE)
  HSI_VALUE=16000000U
)

# Linker options
target_link_options(${PROJECT_NAME} PRIVATE 
  # User defined linker options
)

# Add additional linker search directories
target_link_directories(${PROJECT_NAME} PRIVATE
  # Add additional linker search directories here
)

# Add additional linker libraries
target_link_libraries(${PROJECT_NAME} PRIVATE
  # Add additional linker libraries here
)
