
add_executable(levx_item1 item1.c)
set_module_type(levx_item1 win32cui)
add_dependencies(levx_item1 psdk)
add_importlibs(levx_item1 ole32 oleaut32 msvcrt kernel32)
