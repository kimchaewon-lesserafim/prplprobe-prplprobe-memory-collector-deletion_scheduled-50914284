find_package(Protobuf CONFIG)
if (NOT Protobuf_FOUND)
  find_package(Protobuf REQUIRED)
endif()

set(SOURCES
    memory.cc
    )

source_group(TREE ${CMAKE_CURRENT_SOURCE_DIR} FILES ${SOURCES})

# For test target we need to link memory-module objects extect main function because it would be run.
# To avoid that undesired behaviour, we create an object lib (memory_obj) which is linked with both memory-module and test_memory-module executables.
# memory-module will add main.cc in addition to SOURCES files to add main function.
add_library(memory_obj OBJECT ${SOURCES})
target_include_directories(memory_obj PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/../include)
target_link_libraries(memory_obj PUBLIC protobuf::libprotobuf sahtrace prplprobe)
