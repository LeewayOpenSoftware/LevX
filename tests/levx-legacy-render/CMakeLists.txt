
add_executable(levx_legacy_render legacy_render.c d3d8_render.c)
set_module_type(levx_legacy_render win32cui)
add_dependencies(levx_legacy_render psdk)
add_importlibs(levx_legacy_render msvcrt kernel32 user32 gdi32)
