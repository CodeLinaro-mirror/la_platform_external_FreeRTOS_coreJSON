cmake_minimum_required(VERSION 2.8.9)
project (corejson)

#
# target corejson
#
set(TARGET_LIB_COREJSON corejson)

# sources
set(LIB_COREJSON_SOURCES
   source/core_json.c
)

include_directories(BEFORE
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/source/include
)

install(FILES source/include/core_json.h
        DESTINATION include)

# build library
add_library(${TARGET_LIB_COREJSON} SHARED ${LIB_COREJSON_SOURCES})

# install to target
install ( TARGETS ${TARGET_LIB_COREJSON}
          ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
          LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR} )
