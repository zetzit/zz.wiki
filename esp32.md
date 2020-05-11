## using zz in the esp32 sdk (ESP-IDF)


1. export a CMakeFile.txt for your library with "zz export esp32"
2. in your esp projects CMakeLists.txt, use set(EXTRA_COMPONENT_DIRS path/to/some/zzlib/)
3. in your mains CMakeLists.txt specify add the zz component in idf_component_register(REQUIRES <here>

