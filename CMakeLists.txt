cmake_minimum_required(VERSION 3.28.3)
project(calculon
    VERSION 1.0.0
    DESCRIPTION "Simple calculation lib"
)

# Тип сборки Debug или Release
if(NOT DEFINED CMAKE_CONFIGURATION_TYPES) # Значит одноконфигурационный генератор
    if(NOT DEFINED CMAKE_BUILD_TYPE OR CMAKE_BUILD_TYPE STREQUAL "")  # Тип сборки не указан
        set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE) # Выбираем Release
    endif()
    # Ограничивает допустимые значения CMAKE_BUILD_TYPE в GUI cmake. Нам не нужно, но пусть будет
    set_property(CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS "Debug" "Release")
endif()

# Булево значение для выбора типа библиотеки. По умолчанию статическая. Будет видна в GUI cmake
option(CALCULON_BUILD_SHARED_LIB "Is build shared lib" OFF)

if(CALCULON_BUILD_SHARED_LIB)
    add_library(calculon SHARED)
else()
    add_library(calculon STATIC)
endif()

add_library(calculon::calculon ALIAS calculon) # Псевдоним цели calculon. "Заворачиваем" цель в простанстро имён calculon

set_target_properties(calculon PROPERTIES
    VERSION ${PROJECT_VERSION}          # Версия библиотеки. Добавляется к имени дин. библиотеки
    SOVERSION ${PROJECT_VERSION_MAJOR}  # Добавляется к имени ссылки на дин. библиотеку (.so)
    DEBUG_POSTFIX "d"     # Добавится в конец имени, если сборка в Debug
    RELEASE_POSTFIX ""    # Добавится в конец имени, если сборка в Release
)

set(sources  # Создаём переменную "sources" - список всех источников
    include/calculon/export.h
    include/calculon/div.h
    include/calculon/mult.h
    include/calculon/sub.h
    include/calculon/sum.h
    include/calculon.h
    src/div.cpp
    src/mult.cpp
    src/sub.cpp
    src/sum.cpp
)
# Привязываем исходники к цели. Раньше мы их указывали прямо в add_library
target_sources(calculon PRIVATE ${sources})
# Чтобы в MSVC были показаны источники. Не нужно, если не использовать Visual Studio
source_group(TREE "${CMAKE_CURRENT_SOURCE_DIR}" FILES ${sources})

target_include_directories(calculon
    PUBLIC
        "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>"  # Наши .h файлы
        "$<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/include>"  # Будут сгененрированы далее
)

# Автоматически генерируем специальный заголовочный файл для правильного экспорта функций из библиотек
include(GenerateExportHeader)
set(export_file_name "export_shared.h")

if(NOT CALCULON_BUILD_SHARED_LIB)
    set(export_file_name "export_static.h")
endif()

generate_export_header(calculon EXPORT_FILE_NAME include/calculon/${export_file_name})

# Если CALCULON_BUILD_SHARED_LIB не ON, то препроцессору С++ будет передан макрос CALCULON_STATIC_DEFINE
# этот макрос используется в файле, который был сгенерирован выше
target_compile_definitions(calculon PUBLIC "$<$<NOT:$<BOOL:${CALCULON_BUILD_SHARED_LIB}>>:CALCULON_STATIC_DEFINE>")


# is_top_level будет True, если проект собирается сам по себе и False, если в составе другого проекта
string(COMPARE EQUAL "${CMAKE_SOURCE_DIR}" "${CMAKE_CURRENT_SOURCE_DIR}" is_top_level)

# Булево значение - будет ли создана ЦЕЛЬ install. Будет видна в GUI cmake
# Если проект собирается сам по себе, то по умолчанию - Да, если в составе другого, то - Нет 
option(CALCULON_INSTALL "Generate target for installing calculon" ${is_top_level})

if(CALCULON_INSTALL AND NOT CMAKE_SKIP_INSTALL_RULES) # Отвечает за установку
    include(GNUInstallDirs) # Набор стандартных путей установки для Linux
    include(CMakePackageConfigHelpers) # Функции для генерации конфигов для find_package

    set(CALCULON_INSTALL_CMAKEDIR "${CMAKE_INSTALL_LIBDIR}/cmake/calculon" CACHE STRING
        "Install path for calculon package-related CMake files")

    configure_package_config_file(cmake/calculon-config.cmake.in calculon-config.cmake
        INSTALL_DESTINATION "${CALCULON_INSTALL_CMAKEDIR}")
    
    # Генерируем файл с версией библиотеки
    write_basic_package_version_file(calculon-config-version.cmake
        COMPATIBILITY SameMajorVersion)

    install(TARGETS calculon EXPORT calculon_export
        RUNTIME COMPONENT calculon
        LIBRARY COMPONENT calculon NAMELINK_COMPONENT calculon-dev
        ARCHIVE COMPONENT calculon-dev
        INCLUDES DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}")

    install(DIRECTORY include/
        TYPE INCLUDE
        COMPONENT calculon-dev)
        
    install(FILES "${CMAKE_CURRENT_BINARY_DIR}/include/calculon/${export_file_name}"
        COMPONENT calculon-dev
        DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/calculon")

    set(targets_file "calculon-shared-targets.cmake")

    if(NOT CALCULON_BUILD_SHARED_LIB)
        set(targets_file "calculon-static-targets.cmake")
    endif()

    install(EXPORT calculon_export
        COMPONENT calculon-dev
        FILE "${targets_file}"
        DESTINATION "${CALCULON_INSTALL_CMAKEDIR}"
        NAMESPACE calculon::)

    install(FILES
        "${CMAKE_CURRENT_BINARY_DIR}/calculon-config.cmake"
        "${CMAKE_CURRENT_BINARY_DIR}/calculon-config-version.cmake"
        COMPONENT calculon-dev
        DESTINATION "${CALCULON_INSTALL_CMAKEDIR}")

    if(MSVC)
        set(pdb_file "")
        set(pdb_file_destination "")

        if(CALCULON_BUILD_SHARED_LIB)
            set(pdb_file "$<TARGET_PDB_FILE:calculon>")
            set(pdb_file_destination "${CMAKE_INSTALL_BINDIR}")
        else()
            # TARGET_PDB_FILE does not work for pdb file generated for static library build, determining it manually
            set(pdb_file "$<TARGET_FILE_DIR:calculon>/$<TARGET_FILE_PREFIX:calculon>$<TARGET_FILE_BASE_NAME:calculon>.pdb")
            set(pdb_file_destination "${CMAKE_INSTALL_LIBDIR}")
        endif()

        install(FILES "${pdb_file}"
            COMPONENT calculon-dev
            CONFIGURATIONS Debug
            DESTINATION "${pdb_file_destination}"
            OPTIONAL)
    endif()
endif()