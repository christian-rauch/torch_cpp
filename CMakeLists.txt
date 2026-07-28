cmake_minimum_required(VERSION 3.16 FATAL_ERROR)
project(torch_cpp CXX)

set(TORCH_URL       https://download.pytorch.org/libtorch/cu134/libtorch-shared-with-deps-2.15.0%2Bcu134.zip)
set(TORCH_URL_MD5   dba49be222c8dc1ba3decd61259018ee)

include(ExternalProject)
ExternalProject_Add(torch_archive
  URL               ${TORCH_URL}
  URL_MD5           ${TORCH_URL_MD5}
  PREFIX            torch_archive
  DOWNLOAD_EXTRACT_TIMESTAMP False
  CONFIGURE_COMMAND ""
  BUILD_COMMAND     ""
  INSTALL_COMMAND   ""
)

ExternalProject_Get_Property(torch_archive SOURCE_DIR)

set(TORCH_PATH ${SOURCE_DIR})


# https://github.com/ros2/rosidl_buffer_backends/blob/main/libtorch_vendor/CMakeLists.txt
install(CODE "
file(GLOB _torch_libs
    \"${TORCH_PATH}/lib/*.so\"
    \"${TORCH_PATH}/lib/*.so.*\"
)
foreach(_lt IN LISTS _torch_libs)
    if(EXISTS \"\${_lt}\" AND NOT IS_SYMLINK \"\${_lt}\")
        message(STATUS \"Stripping unneeded symbols from \${_lt}\")
        execute_process(
            COMMAND strip --strip-unneeded \"\${_lt}\"
            OUTPUT_QUIET ERROR_QUIET
        )
    endif()
endforeach()
")

# manually install header, libraries and config files

install(DIRECTORY ${TORCH_PATH}/include/
    DESTINATION include
    FILES_MATCHING PATTERN "*.h*"
)

install(DIRECTORY ${TORCH_PATH}/lib/
    DESTINATION lib
)

install(DIRECTORY ${TORCH_PATH}/share/
    DESTINATION share
)
