cmake_minimum_required(VERSION 3.22)

#
# This file is generated only once,
# and is not re-generated if converter is called multiple times.
#
# User is free to modify the file as much as necessary
#

# Setup compiler settings
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS ON)


# Define the build type
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Debug")
endif()

# Set the project name
set(CMAKE_PROJECT_NAME 001_subscriber_publisher)

# Enable compile command to ease indexing with e.g. clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS TRUE)

# Core project settings
project(${CMAKE_PROJECT_NAME})
message("Build type: " ${CMAKE_BUILD_TYPE})

# Enable CMake support for ASM and C languages
enable_language(C ASM)

# Create an executable object type
add_executable(${CMAKE_PROJECT_NAME})

# Add STM32CubeMX generated sources
add_subdirectory(cmake/stm32cubemx)

# Link directories setup
target_link_directories(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined library search paths
)

# Add sources to executable
target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    IOT_SDK
    # Add user sources here
)

# Add include paths
target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/Core/Src
    ${CMAKE_CURRENT_SOURCE_DIR}/IOT_SDK/BSP
    ${CMAKE_CURRENT_SOURCE_DIR}/IOT_SDK/BSP/utils
    ${CMAKE_CURRENT_SOURCE_DIR}/IOT_SDK/config
    ${CMAKE_CURRENT_SOURCE_DIR}/IOT_SDK/mqtt_helper
    ${CMAKE_CURRENT_SOURCE_DIR}/IOT_SDK/Thirdparty/FreeRTOS-Kernel/include
    ${CMAKE_CURRENT_SOURCE_DIR}/IOT_SDK/Thirdparty/FreeRTOS-Kernel/portable/GCC/ARM_CM4F
    ${CMAKE_CURRENT_SOURCE_DIR}/IOT_SDK/Thirdparty/FreeRTOS-Kernel
    ${CMAKE_CURRENT_SOURCE_DIR}/IOT_SDK/Thirdparty/aws-iot-device-sdk-libraries/standard/coreJSON/source/include
    ${CMAKE_CURRENT_SOURCE_DIR}/IOT_SDK/Thirdparty/aws-iot-device-sdk-libraries/standard/logging-stack
    ${CMAKE_CURRENT_SOURCE_DIR}/IOT_SDK/Thirdparty/aws-iot-device-sdk-libraries/aws/aws-iot-core-mqtt-file-streams/source/include
    ${CMAKE_CURRENT_SOURCE_DIR}/IOT_SDK/Thirdparty/aws-iot-device-sdk-libraries/3rdparty/tinycbor/src
    ${CMAKE_CURRENT_SOURCE_DIR}/IOT_SDK/Thirdparty/aws-iot-device-sdk-libraries/aws/Jobs-for-AWS-IoT-embedded-sdk/source/include
    ${CMAKE_CURRENT_SOURCE_DIR}/IOT_SDK/Thirdparty/aws-iot-device-sdk-libraries/aws/Jobs-for-AWS-IoT-embedded-sdk/source/otaJobParser/include
    ${CMAKE_CURRENT_SOURCE_DIR}/Middlewares/Third_Party/Infineon_Wireless_Connectivity/aws-iot-device-sdk-embedded-C/platform/include
    ${CMAKE_CURRENT_SOURCE_DIR}/Middlewares/Third_Party/Infineon_Wireless_Connectivity/aws-iot-device-sdk-embedded-C/libraries/standard/coreMQTT
    ${CMAKE_CURRENT_SOURCE_DIR}/Middlewares/Third_Party/Infineon_Wireless_Connectivity/aws-iot-device-sdk-embedded-C/libraries/standard/coreMQTT/source/include
    ${CMAKE_CURRENT_SOURCE_DIR}/Middlewares/Third_Party/Infineon_Wireless_Connectivity/aws-iot-device-sdk-embedded-C/libraries/standard/coreMQTT/source/interface
    ${CMAKE_CURRENT_SOURCE_DIR}/Middlewares/Third_Party/Infineon_Wireless_Connectivity/aws-iot-device-sdk-embedded-C/libraries/standard/backoffAlgorithm/source/include
)

# Add project symbols (macros)
if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/IOT_SDK/config/mbedtls_config.h")
    target_compile_definitions(${CMAKE_PROJECT_NAME} PRIVATE
        MBEDTLS_CONFIG_FILE="mbedtls_config.h"
    )
endif()

# Remove wrong libob.a library dependency when using cpp files
list(REMOVE_ITEM CMAKE_C_IMPLICIT_LINK_LIBRARIES ob)

# Add linked libraries
target_link_libraries(${CMAKE_PROJECT_NAME}
    stm32cubemx

    # Add user defined libraries
)
