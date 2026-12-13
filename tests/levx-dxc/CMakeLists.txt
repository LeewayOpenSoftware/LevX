
add_executable(levx_dxc dxc_diff.cpp)
set_module_type(levx_dxc win32cui)
add_dependencies(levx_dxc psdk)
target_include_directories(levx_dxc PRIVATE ${REACTOS_SOURCE_DIR}/sdk/include/psdk)
target_link_libraries(levx_dxc cpprt uuid)
add_importlibs(levx_dxc msvcrt kernel32)

# Level 2: drives dxcompiler.dll over the sm6/ fixture set (sm6/CASES.txt).
add_executable(levx_dxc_sm6 dxc_sm6.cpp)
set_module_type(levx_dxc_sm6 win32cui)
add_dependencies(levx_dxc_sm6 psdk)
target_include_directories(levx_dxc_sm6 PRIVATE ${REACTOS_SOURCE_DIR}/sdk/include/psdk)
target_link_libraries(levx_dxc_sm6 cpprt uuid)
add_importlibs(levx_dxc_sm6 msvcrt kernel32)
