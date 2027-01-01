cmake_minimum_required(VERSION 3.22)
project(outfit_modify LANGUAGES CXX)

# The host requires plugins to use the dynamic CRT (/MD) for manual mapping.

include(FetchContent)
set(JSON_BuildTests OFF CACHE BOOL "" FORCE)
set(JSON_Install OFF CACHE BOOL "" FORCE)
set(JSON_MultipleHeaders OFF CACHE BOOL "" FORCE)
FetchContent_Declare(
    nlohmann_json
    URL https://github.com/nlohmann/json/releases/download/v3.11.3/json.tar.xz
    URL_HASH SHA256=d6c65aca6b1ed68e7a182f4757257b107ae403032760ed6ef121c9d55e81757d
    DOWNLOAD_EXTRACT_TIMESTAMP TRUE
)
FetchContent_MakeAvailable(nlohmann_json)

find_package(CabbirdSDK 1 CONFIG REQUIRED)

set(plugin_manifest "${CMAKE_CURRENT_SOURCE_DIR}/plugins/outfit_modify/manifest.json")
set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS "${plugin_manifest}")
file(READ "${plugin_manifest}" plugin_manifest_json)
foreach(field IN ITEMS id name author version)
    string(JSON PLUGIN_${field} GET "${plugin_manifest_json}" ${field})
    string(REPLACE "\\" "\\\\" PLUGIN_${field} "${PLUGIN_${field}}")
    string(REPLACE "\"" "\\\"" PLUGIN_${field} "${PLUGIN_${field}}")
endforeach()
configure_file(cmake/plugin_metadata.hpp.in generated/plugin_metadata.hpp @ONLY)

cabbird_add_plugin(outfit_modify
    SOURCES
        plugins/outfit_modify/plugin.cpp
        plugins/outfit_modify/runtime.cpp
        plugins/outfit_modify/world.cpp
        plugins/outfit_modify/world_dorm.cpp
        plugins/outfit_modify/world_wardrobe.cpp
    MANIFEST "${plugin_manifest}"
    PACKAGE_NAME outfit_modify
    OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/packages/outfit_modify")
target_compile_features(outfit_modify PRIVATE cxx_std_20)
target_include_directories(outfit_modify PRIVATE
    "${CMAKE_CURRENT_BINARY_DIR}/generated"
    "${CMAKE_CURRENT_SOURCE_DIR}/include")
target_link_libraries(outfit_modify PRIVATE nlohmann_json::nlohmann_json)
target_compile_options(outfit_modify PRIVATE /utf-8)
