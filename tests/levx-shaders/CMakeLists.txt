
add_executable(levx_shaders shaders.c)
set_module_type(levx_shaders win32cui)
add_dependencies(levx_shaders psdk)
add_importlibs(levx_shaders msvcrt kernel32)
