cmake_minimum_required(VERSION 3.12)
project(RaviDist)

set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} "${CMAKE_SOURCE_DIR}/cmake")

if (WIN32)
  install(DIRECTORY include/win64/openblas/
        DESTINATION include/openblas)
  install(DIRECTORY include/win64/openssl/
        DESTINATION include/openssl)
  install(DIRECTORY include/win64/libuv/
        DESTINATION include/libuv)
  # libjpeg-turbo, libpng and zlib; here CMake finds them without further settings
  install(DIRECTORY include/win64/image/
        DESTINATION include)
  install(DIRECTORY bin/win64/
        DESTINATION bin)
  install(DIRECTORY lib/win64/
        DESTINATION lib)
endif(WIN32)

if (UNIX)
  find_package(LAPACK REQUIRED)
endif(UNIX)

