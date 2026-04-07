cmake_minimum_required(VERSION 3.5)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)

set(EXTRA_COMPONENT_DIRS $ENV{IDF_PATH}/example/common_components/protocol_examples_common)

set(EXTRA_COMPONENT_DIRS ${CMAKE_CURRENT_LIST_DIR}/component)

project(AirSENSE_ESP32-IDF_RTOS)

