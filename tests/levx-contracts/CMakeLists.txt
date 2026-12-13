
add_executable(levx_contracts contracts.c)
set_module_type(levx_contracts win32cui)
add_dependencies(levx_contracts psdk)
add_importlibs(levx_contracts msvcrt kernel32)

add_executable(levx_d2d_geometry d2d-geometry.c)
set_module_type(levx_d2d_geometry win32cui)
add_dependencies(levx_d2d_geometry psdk)
add_importlibs(levx_d2d_geometry msvcrt kernel32)

add_executable(levx_dwrite_hittest dwrite-hittest.c)
set_module_type(levx_dwrite_hittest win32cui)
add_dependencies(levx_dwrite_hittest psdk)
add_importlibs(levx_dwrite_hittest msvcrt kernel32 dwrite)

add_executable(levx_input_contracts input-contracts.c)
set_module_type(levx_input_contracts win32cui)
add_dependencies(levx_input_contracts psdk)
add_importlibs(levx_input_contracts msvcrt kernel32 dinput8 hid setupapi)
