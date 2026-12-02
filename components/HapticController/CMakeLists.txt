idf_component_register(
    SRCS "PwmController.cpp" "HapticController.cpp"
    INCLUDE_DIRS "include"
    REQUIRES nvs_flash bt esp_driver_ledc GPtimer
)
target_compile_options(${COMPONENT_LIB} PRIVATE -Wno-switch -Wno-missing-field-initializers)