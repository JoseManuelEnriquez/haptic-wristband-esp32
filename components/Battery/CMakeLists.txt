idf_component_register(SRCS "battery.cpp"
                      INCLUDE_DIRS "include"
                      REQUIRES esp_adc esp_driver_gpio)

target_compile_options(${COMPONENT_LIB} PRIVATE -Wno-switch -Wno-missing-field-initializers)