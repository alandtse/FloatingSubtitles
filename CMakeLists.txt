cmake_minimum_required(VERSION 3.20)
set(NAME "po3_FloatingSubtitles" CACHE STRING "")
set(VERSION 3.3.4 CACHE STRING "")
# VR variant counter appended as the 4th version part. 0 = base (Nexus shows the
# 3-part upstream version); bump to 1+ for a re-release on the same upstream base
# (Nexus then shows all 4 parts).
set(VR_VERSION 0)

# ---- Options ----

option(COPY_BUILD "Copy the build output to the Skyrim directory." TRUE)

# ---- Cache build vars ----

macro(set_from_environment VARIABLE)
	if (NOT DEFINED ${VARIABLE} AND DEFINED ENV{${VARIABLE}})
		set(${VARIABLE} $ENV{${VARIABLE}})
	endif ()
endmacro()

macro(find_commonlib_path)
	if (NOT DEFINED CommonLibPath OR "${CommonLibPath}" STREQUAL "" OR "${CommonLibPath}" STREQUAL "CommonLibPath-NOTFOUND")
		if (CommonLibName AND NOT ${CommonLibName} STREQUAL "")
			set_from_environment(${CommonLibName}Path)
			if (DEFINED ${CommonLibName}Path AND NOT "${${CommonLibName}Path}" STREQUAL "" AND EXISTS "${${CommonLibName}Path}/include/REX/REX/Singleton.h")
				# Also check if it is modern
				if (EXISTS "${${CommonLibName}Path}/include/RE/G/GameSettingCollection.h")
					file(READ "${${CommonLibName}Path}/include/RE/G/GameSettingCollection.h" GAME_SETTING_CONTENT)
					if (GAME_SETTING_CONTENT MATCHES "namespace literals")
						set(CommonLibPath ${${CommonLibName}Path})
					endif()
				endif()
			endif()

			if (NOT DEFINED CommonLibPath OR "${CommonLibPath}" STREQUAL "" OR "${CommonLibPath}" STREQUAL "CommonLibPath-NOTFOUND")
				# Check if the local extern path exists and is modern/complete
				find_path(LocalCommonLibPath
					include/REL/Relocation.h
					PATHS extern/${CommonLibName}
				)
				if (LocalCommonLibPath AND EXISTS "${LocalCommonLibPath}/include/REX/REX/Singleton.h" AND EXISTS "${LocalCommonLibPath}/include/RE/G/GameSettingCollection.h")
					file(READ "${LocalCommonLibPath}/include/RE/G/GameSettingCollection.h" GAME_SETTING_CONTENT)
					if (GAME_SETTING_CONTENT MATCHES "namespace literals")
						set(CommonLibPath ${LocalCommonLibPath})
					endif()
				endif()
			endif()

			if (NOT DEFINED CommonLibPath OR "${CommonLibPath}" STREQUAL "" OR "${CommonLibPath}" STREQUAL "CommonLibPath-NOTFOUND" OR "${CommonLibPath}" STREQUAL "LocalCommonLibPath-NOTFOUND")
				# Fallback to the modern CommonLibVR inside the sandbox
				set(CommonLibPath "${CMAKE_CURRENT_SOURCE_DIR}/extern/CommonLibVR")
			endif()
		endif()
	endif()
endmacro()

set_from_environment(VCPKG_ROOT)
# One universal build: every runtime is enabled and SE/AE/VR are detected at runtime
# (REL::Module / stl::IsVR), so a single NG DLL loads and renders correctly on all of
# them — no per-runtime variants. Built against the bundled NG CommonLib, whose runtime
# accessors (GetRuntimeData/GetVRRuntimeData/VariantOffset) the non-NG CommonLibSSE lacks.
add_compile_definitions(SKYRIM_SUPPORT_VR)
add_compile_definitions(_CRT_SECURE_NO_WARNINGS)
set(CommonLibName "CommonLibSSE")
set(CommonLibPath "${CMAKE_CURRENT_SOURCE_DIR}/extern/CommonLibVR")
set(ENABLE_SKYRIM_SE ON CACHE BOOL "" FORCE)
set(ENABLE_SKYRIM_AE ON CACHE BOOL "" FORCE)
set(ENABLE_SKYRIM_VR ON CACHE BOOL "" FORCE)
set(BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(VERSION ${VERSION}.${VR_VERSION})

# Deploy to every Skyrim install that's configured; the same DLL serves all of them.
set_from_environment(Skyrim64Path)
set_from_environment(SkyrimAEPath)
set_from_environment(SkyrimVRPath)

find_commonlib_path()
message(
	STATUS
	"Building ${NAME} ${VERSION} (universal SE/AE/VR) with ${CommonLibName} at ${CommonLibPath}."
)

if (DEFINED VCPKG_ROOT)
	set(CMAKE_TOOLCHAIN_FILE "${VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake" CACHE STRING "")
	set(VCPKG_TARGET_TRIPLET "x64-windows-static" CACHE STRING "")
else ()
	message(
		WARNING
		"Variable VCPKG_ROOT is not set. Continuing without vcpkg."
	)
endif ()

set(Boost_USE_STATIC_RUNTIME OFF CACHE BOOL "")
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>" CACHE STRING "")

# ---- Project ----

project(
	${NAME}
	VERSION ${VERSION}
	LANGUAGES CXX
)

configure_file(
	${CMAKE_CURRENT_SOURCE_DIR}/cmake/Version.h.in
	${CMAKE_CURRENT_BINARY_DIR}/include/Version.h
	@ONLY
)

configure_file(
	${CMAKE_CURRENT_SOURCE_DIR}/cmake/version.rc.in
	${CMAKE_CURRENT_BINARY_DIR}/version.rc
	@ONLY
)

# ---- Include guards ----

if(PROJECT_SOURCE_DIR STREQUAL PROJECT_BINARY_DIR)
	message(
		FATAL_ERROR
			"In-source builds not allowed. Please make a new directory (called a build directory) and run CMake from there."
	)
endif()

# ---- Globals ----

add_compile_definitions(
	SKSE_SUPPORT_XBYAK
)

if (MSVC)
	if (NOT ${CMAKE_GENERATOR} STREQUAL "Ninja")
		add_compile_options(
			/MP	# Build with Multiple Processes
		)
	endif ()
endif ()

set(CMAKE_INTERPROCEDURAL_OPTIMIZATION ON)
set(CMAKE_INTERPROCEDURAL_OPTIMIZATION_DEBUG OFF)

set(Boost_USE_STATIC_LIBS ON)

# ---- Dependencies ----
if (DEFINED CommonLibPath AND NOT ${CommonLibPath} STREQUAL "" AND IS_DIRECTORY ${CommonLibPath})
	add_subdirectory(${CommonLibPath} ${CommonLibName})
else ()
	message(
		FATAL_ERROR
		"Variable ${CommonLibName}Path is not set or in extern/."
	)
endif()

find_package(boost_unordered CONFIG REQUIRED)
find_package(Freetype REQUIRED)
find_package(imgui CONFIG REQUIRED)
find_package(nlohmann_json CONFIG REQUIRED)

include(FetchContent)
FetchContent_Declare(
	ImGuiVRHelper
	GIT_REPOSITORY https://github.com/alandtse/imgui-vr-helper.git
	GIT_TAG        v1.5.1  # world-quad API (interface 004) + occlusion/depth-scale fixes (#15)
	SOURCE_SUBDIR  api
)
FetchContent_MakeAvailable(ImGuiVRHelper)

find_path(CLIB_UTIL_INCLUDE_DIRS "ClibUtil/utils.hpp")
find_path(SRELL_INCLUDE_DIRS "srell.hpp")

# ---- Add source files ----

include(cmake/headerlist.cmake)
include(cmake/sourcelist.cmake)

source_group(
	TREE
		${CMAKE_CURRENT_SOURCE_DIR}
	FILES
		${headers}
		${sources}
)

source_group(
	TREE
		${CMAKE_CURRENT_BINARY_DIR}
	FILES
		${CMAKE_CURRENT_BINARY_DIR}/include/Version.h
)

# ---- Create DLL ----

add_library(
	${PROJECT_NAME}
	SHARED
	${headers}
	${sources}
	${CMAKE_CURRENT_BINARY_DIR}/include/Version.h
	${CMAKE_CURRENT_BINARY_DIR}/version.rc
	.clang-format
	.editorconfig
)

target_compile_features(
	${PROJECT_NAME}
	PRIVATE
		cxx_std_23
)

target_compile_definitions(
	${PROJECT_NAME}
	PRIVATE
		_UNICODE
)

target_include_directories(
	${PROJECT_NAME}
	PRIVATE
		${CMAKE_CURRENT_BINARY_DIR}/include
		${CMAKE_CURRENT_SOURCE_DIR}/src
		${CLIB_UTIL_INCLUDE_DIRS}
)

target_link_libraries(
	${PROJECT_NAME}
	PRIVATE
		${CommonLibName}::${CommonLibName}
		Boost::unordered
		Freetype::Freetype
		imgui::imgui
		ImGuiVRHelper::api
		nlohmann_json::nlohmann_json
)

target_precompile_headers(
	${PROJECT_NAME}
	PRIVATE
		src/PCH.h
)

if (MSVC)
	target_compile_options(
		${PROJECT_NAME}
		PRIVATE
			/sdl             # Enable Additional Security Checks
			/utf-8           # Set Source and Executable character sets to UTF-8
			/Zi              # Debug Information Format

			/permissive-     # Standards conformance
			/Zc:preprocessor # Enable preprocessor conformance mode

			/wd4200          # nonstandard extension used : zero-sized array in struct/union

			"$<$<CONFIG:DEBUG>:>"
			"$<$<CONFIG:RELEASE>:/Zc:inline;/JMC-;/Ob3>"
	)

	target_link_options(
		${PROJECT_NAME}
		PRIVATE
			"$<$<CONFIG:DEBUG>:/INCREMENTAL;/OPT:NOREF;/OPT:NOICF>"
			"$<$<CONFIG:RELEASE>:/INCREMENTAL:NO;/OPT:REF;/OPT:ICF;/DEBUG:FULL>"
	)
endif ()

include(FetchContent)
FetchContent_Declare(EmbedLicenses GIT_REPOSITORY https://github.com/alandtse/embed-licenses.git GIT_TAG v0.2.0)
FetchContent_MakeAvailable(EmbedLicenses)
target_embed_licenses(${PROJECT_NAME} BUNDLED licenses/* "${CommonLibPath}" "${CommonLibPath}/extern/openvr" EXCLUDE boost-cmake boost-uninstall)

# ---- Post build ----

if (COPY_BUILD)
	set(deployed FALSE)
	foreach (game_path "${Skyrim64Path}" "${SkyrimAEPath}" "${SkyrimVRPath}")
		if (game_path AND IS_DIRECTORY "${game_path}")
			add_custom_command(
				TARGET ${PROJECT_NAME}
				POST_BUILD
				# Deploy the plugin plus the mod's Data assets (MCM config, translations,
				# esp, scripts) so a dev build fully refreshes the install — not just the DLL.
				COMMAND ${CMAKE_COMMAND} -E make_directory "${game_path}/SKSE/Plugins"
				COMMAND ${CMAKE_COMMAND} -E copy $<TARGET_FILE:${PROJECT_NAME}> "${game_path}/SKSE/Plugins/"
				COMMAND ${CMAKE_COMMAND} -E copy $<TARGET_PDB_FILE:${PROJECT_NAME}> "${game_path}/SKSE/Plugins/"
				COMMAND ${CMAKE_COMMAND} -E copy_directory "${CMAKE_CURRENT_SOURCE_DIR}/Skyrim/Data" "${game_path}"
			)
			# VR ships a narrower per-platform default (wrap width). Overlay the VR-only Data-vr
			# on top of the shared Data for the SkyrimVR install only, after the main copy.
			if (game_path STREQUAL "${SkyrimVRPath}")
				add_custom_command(
					TARGET ${PROJECT_NAME}
					POST_BUILD
					COMMAND ${CMAKE_COMMAND} -E copy_directory "${CMAKE_CURRENT_SOURCE_DIR}/Skyrim/Data-vr" "${game_path}"
				)
			endif ()
			set(deployed TRUE)
		endif ()
	endforeach ()
	if (NOT deployed)
		message(
			WARNING
			"No Skyrim install path is set (Skyrim64Path/SkyrimAEPath/SkyrimVRPath). Skipping post-build copy."
		)
	endif ()
endif ()
