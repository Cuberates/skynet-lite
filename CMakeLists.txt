cmake_minimum_required(VERSION 3.5)

if(POLICY CMP0071)
    cmake_policy(SET CMP0071 NEW)
endif()

project(skynet-lite LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)

# Qt
if(APPLE)
   list(PREPEND CMAKE_PREFIX_PATH "/opt/homebrew/opt/qt@5")
endif()
find_package(Qt5 COMPONENTS Core Widgets Gui Network REQUIRED)
list(APPEND libs Qt5::Core Qt5::Gui Qt5::Widgets Qt5::Network)

# Protobuf
find_package(Protobuf REQUIRED)
file(GLOB PROTO_FILES CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/proto/*.proto")
protobuf_generate_cpp(PROTO_SOURCES PROTO_HEADERS ${PROTO_FILES})

add_executable(skynet-lite 
   src/modules/main.cpp
   src/modules/mainwindow.cpp
   src/modules/mainwindow.h
   ${PROTO_SOURCES}
   ${PROTO_HEADERS}
)

target_include_directories(skynet-lite PRIVATE "${CMAKE_CURRENT_BINARY_DIR}")

target_link_libraries(skynet-lite PRIVATE
   Qt5::Core
   Qt5::Gui
   Qt5::Widgets
   Qt5::Network
   protobuf::libprotobuf
)
