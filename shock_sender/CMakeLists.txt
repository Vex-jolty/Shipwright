cmake_minimum_required(VERSION 3.26.0 FATAL_ERROR)

project(ShockSender VERSION 0.0.1)

add_library(shock_sender SHARED shock_sender.cpp)

if(POLICY CMP0167)
  cmake_policy(SET CMP0167 NEW)
endif()

find_package(Boost REQUIRED COMPONENTS json)

target_compile_options(shock_sender PRIVATE
	-ffunction-sections
	-fdata-sections
)

target_link_options(shock_sender PRIVATE
	-Wl,--gc-sections
)
if (CMAKE_SYSTEM_NAME STREQUAL "Windows")
	set_source_files_properties(
		shock_sender.cpp
		PROPERTIES
			COMPILE_OPTIONS "-fno-function-sections;-fno-data-sections"
	)

	set_source_files_properties(
		shock_sender.cpp
		PROPERTIES
			COMPILE_OPTIONS "-Wa,-mbig-obj"
	)

	set_target_properties(shock_sender PROPERTIES
		PREFIX ""
		SUFFIX ".dll"
	)
	set(LINKED_LIBS ws2_32 ${Boost_LIBRARIES})
	set(INCLUDE_DIRS ${${Boost_INCLUDE_DIRS}})
else()
	find_package(PkgConfig REQUIRED)
	pkg_check_modules(GTK3 REQUIRED IMPORTED_TARGET gtk+-3.0)
	set(LINKED_LIBS PkgConfig::GTK3 ${Boost_LIBRARIES})
	set(INCLUDE_DIRS ${GTK3_INCLUDE_DIRS} ${Boost_INCLUDE_DIRS})
endif()

target_include_directories(shock_sender PRIVATE ${INCLUDE_DIRS})
target_link_libraries(shock_sender PRIVATE ${LINKED_LIBS})