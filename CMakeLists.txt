cmake_minimum_required(VERSION 3.21)

# --- vcpkg zero-setup bootstrap ---------------------------------------------
# Lets anyone building from a plain source download (e.g. GitHub's "Download
# ZIP", which has no vcpkg and no CMAKE_TOOLCHAIN_FILE set) configure
# successfully with no manual vcpkg install step: if no toolchain file was
# passed in, clone+bootstrap vcpkg straight into the project directory on
# first configure, then point CMAKE_TOOLCHAIN_FILE at it. A full clone (not
# --depth 1 / --filter=blob:none) is used deliberately: vcpkg.json pins a
# builtin-baseline commit that a shallow/partial clone may not have the
# objects for, and would then need extra lazy network fetches to resolve.
if(NOT DEFINED CMAKE_TOOLCHAIN_FILE)
    set(_vcpkg_dir "${CMAKE_CURRENT_SOURCE_DIR}/vcpkg")
    if(NOT EXISTS "${_vcpkg_dir}/scripts/buildsystems/vcpkg.cmake")
        message(STATUS "vcpkg not found - cloning and bootstrapping a local copy into ${_vcpkg_dir} (one-time, needs git+network)")
        find_package(Git REQUIRED)
        execute_process(
            COMMAND "${GIT_EXECUTABLE}" clone https://github.com/microsoft/vcpkg.git "${_vcpkg_dir}"
            RESULT_VARIABLE _vcpkg_clone_result
        )
        if(NOT _vcpkg_clone_result EQUAL 0)
            message(FATAL_ERROR "Failed to clone vcpkg into ${_vcpkg_dir}. Install vcpkg yourself and re-run CMake with -DCMAKE_TOOLCHAIN_FILE=<vcpkg>/scripts/buildsystems/vcpkg.cmake")
        endif()
        if(CMAKE_HOST_WIN32)
            set(_vcpkg_bootstrap "${_vcpkg_dir}/bootstrap-vcpkg.bat")
            # vcpkg's own internal git checkouts of versioned port recipes
            # (under vcpkg/buildtrees/versioning_/...) can exceed Windows'
            # 260-char MAX_PATH once nested under a long project path,
            # failing with "Filename too long". core.longpaths makes Git for
            # Windows use its own \\?\-prefixed file I/O to bypass that,
            # independent of the project's own path length.
            execute_process(COMMAND "${GIT_EXECUTABLE}" -C "${_vcpkg_dir}" config core.longpaths true)
        else()
            set(_vcpkg_bootstrap "${_vcpkg_dir}/bootstrap-vcpkg.sh")
        endif()
        execute_process(COMMAND "${_vcpkg_bootstrap}" -disableMetrics)
    endif()
    set(CMAKE_TOOLCHAIN_FILE "${_vcpkg_dir}/scripts/buildsystems/vcpkg.cmake" CACHE STRING "Vcpkg toolchain file")
endif()
# -----------------------------------------------------------------------------

project(CSM_thesis)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# 1. Find all .cpp files under src/, excluding main.cpp
file(GLOB_RECURSE SOURCES "src/*.cpp")
list(REMOVE_ITEM SOURCES "${CMAKE_CURRENT_SOURCE_DIR}/src/main.cpp")

# 2. Find packages
find_package(SDL3          REQUIRED)
find_package(SDL3_image    REQUIRED)
find_package(GLEW          REQUIRED)
find_package(glm           REQUIRED)
find_package(imgui         CONFIG REQUIRED)
find_package(tinyobjloader CONFIG REQUIRED)

# 3. Static library from all sources except main.cpp
#    PUBLIC properties propagate automatically to tests and the main executable.
add_library(CSM_lib STATIC ${SOURCES})

target_compile_definitions(CSM_lib PUBLIC
    interface=struct
    PROJECT_ROOT="${CMAKE_CURRENT_SOURCE_DIR}/"
    GLM_ENABLE_EXPERIMENTAL
    $<$<CONFIG:Debug>:DEBUG>
    IMGUI_HAS_DOCK
)

target_include_directories(CSM_lib PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/src
    ${CMAKE_CURRENT_SOURCE_DIR}/src/Headers
    ${CMAKE_CURRENT_SOURCE_DIR}/src/Interfaces
    ${CMAKE_CURRENT_SOURCE_DIR}/src/Utils
)

target_link_libraries(CSM_lib PUBLIC
    SDL3::SDL3
    SDL3_image::SDL3_image
    GLEW::GLEW
    glm::glm
    imgui::imgui
    tinyobjloader::tinyobjloader
)

# 4. Main executable — only needs main.cpp; everything else via CSM_lib
add_executable(${PROJECT_NAME} "${CMAKE_CURRENT_SOURCE_DIR}/src/main.cpp")
target_link_libraries(${PROJECT_NAME} PRIVATE CSM_lib)

# 5. Copy all runtime DLLs next to the executable after each build (Windows):
#    both the vcpkg-built DLLs and the MSVC redistributable DLLs
#    (msvcp140.dll, vcruntime140.dll, ...). Without the latter, the built
#    .exe only runs on machines that already have the matching Visual C++
#    Redistributable installed
if(WIN32)
    set(CMAKE_INSTALL_SYSTEM_RUNTIME_LIBS_SKIP TRUE)
    include(InstallRequiredSystemLibraries)

    add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            $<TARGET_RUNTIME_DLLS:${PROJECT_NAME}>
            ${CMAKE_INSTALL_SYSTEM_RUNTIME_LIBS}
            $<TARGET_FILE_DIR:${PROJECT_NAME}>
        COMMAND_EXPAND_LISTS
    )
endif()

# 6. Optional test targets
option(BUILD_TESTS "Build unit and integration tests" OFF)
if(BUILD_TESTS)
    enable_testing()
    find_package(GTest CONFIG REQUIRED)
    add_subdirectory(tests)
endif()
