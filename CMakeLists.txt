cmake_minimum_required (VERSION 3.16)

# Android keeps clang's default C++ dialect; the Emscripten and native graphs
# pin C++11. iOS pins gnu++11 instead: the Xcode project compiles the same
# sources at gnu++0x, and ios-cmake-build#07 keeps that dialect for the stack.
if (NOT ANDROID)
   if (IOS)
      set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=gnu++11")
   else()
      set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11")
   endif()
endif()

# Source order is not load-bearing; the list is kept as it is.
set(SRC
	src/sound/MemoryStream.cpp
	src/sound/MemoryStream.h
	src/sound/OggStream.cpp
	src/sound/OggStream.h
	src/sound/ResSound.cpp
	src/sound/ResSound.h
	src/sound/Sound.h
	src/sound/SoundInstance.cpp
	src/sound/SoundInstance.h
	src/sound/SoundPlayer.cpp
	src/sound/SoundPlayer.h
	src/sound/SoundSystem.cpp
	src/sound/SoundSystem.h
	src/sound/WavStream.cpp
	src/sound/WavStream.h
	)

# src/sound/emscripten/ holds an alternative emscripten backend --
# SoundEmscripten, SoundHandleEmscripten, SoundSystemEmscripten and their
# headers -- that nothing in this file compiles. Those sources are named here
# only so the unused backend stays discoverable.
add_subdirectory(dependencies/tremor tremor)

# src/sound/oal and src/sound/sdl each define SoundSystem::create(), so a
# platform compiles exactly one of them: Android ships the SDL2 engine and
# does not compile oal, while Emscripten and the native graphs keep the OAL
# engine. The null backend is linked on every platform because it owns
# SoundSystem::instance and is the no-device fallback.
if (ANDROID)
	set (SRC ${SRC}
		src/sound/SdlDeviceStart.cpp
		src/sound/SdlDeviceStart.h
		src/sound/sdl/Mixer.cpp
		src/sound/sdl/Mixer.h
		src/sound/sdl/SoundHandleSDL.cpp
		src/sound/sdl/SoundHandleSDL.h
		src/sound/sdl/SoundPCM.cpp
		src/sound/sdl/SoundPCM.h
		src/sound/sdl/SoundSDL.cpp
		src/sound/sdl/SoundSDL.h
		src/sound/sdl/SoundSystemSDL.cpp
		src/sound/sdl/SoundSystemSDL.h
		src/sound/sdl/VoiceActivity.cpp
		src/sound/sdl/VoiceActivity.h
		)
else ()
	set (SRC ${SRC}
		src/sound/oal/SoundHandleOAL.cpp
		src/sound/oal/SoundHandleOAL.h
		src/sound/oal/SoundOAL.cpp
		src/sound/oal/SoundOAL.h
		src/sound/oal/SoundSystemOAL.cpp
		src/sound/oal/SoundSystemOAL.h
		src/sound/oal/StaticSoundHandleOAL.cpp
		src/sound/oal/StaticSoundHandleOAL.h
		src/sound/oal/StaticStreamOAL.cpp
		src/sound/oal/StaticStreamOAL.h
		src/sound/oal/StreamingSoundHandleOAL.cpp
		src/sound/oal/StreamingSoundHandleOAL.h
		)
endif ()

set (SRC ${SRC}
	src/sound/null/SoundSystemNull.cpp
	src/sound/null/SoundSystemNull.h
	src/sound/null/SoundNull.cpp
	src/sound/null/SoundNull.h
	src/sound/null/SoundHandleNull.cpp
	src/sound/null/SoundHandleNull.h
	)

add_library(oxygine-sound STATIC ${SRC})
if (ANDROID)
	# The define is on this module's own TUs and on every consumer's (the `main`
	# target's compile line has it).
	target_compile_definitions(oxygine-sound PRIVATE OXYGINE_SOUND=1)
	target_compile_definitions(oxygine-sound INTERFACE OXYGINE_SOUND=1)
	# src/sound/SoundHandle.cpp is an empty namespace: it adds no symbol.
	target_sources(oxygine-sound PRIVATE src/sound/SoundHandle.cpp)
endif()
if(EMSCRIPTEN)
	# On this platform AL still arrives as a plain -l name rather than as a
	# target of this project, and tremor is a target and is linked as one. Ogg
	# is neither any more: it is requested as emcc's ogg port, which supplies
	# both its headers and libogg.a. The port is asked for on both lines
	# because the two lines do different work -- emcc installs a port's headers
	# from the compile path, and src/sound/OggStream.cpp (in the SRC list
	# above) includes ogg/ogg.h on this platform too, so the compile copy is
	# what puts that header in the sysroot, while the link copy is what adds
	# libogg.a to the link.
	target_link_libraries(oxygine-sound PUBLIC -lopenal tremor)
	target_compile_options(oxygine-sound PRIVATE -sUSE_OGG=1)
	target_link_options(oxygine-sound PUBLIC -sUSE_OGG=1)

elseif(ANDROID)
	# Android ships the SDL2 engine. SDL2 is a target of the root graph --
	# added before this module -- so naming it here supplies <SDL.h> and its
	# include directories at compile time; the app still loads SDL2 as its
	# shared library. Ogg is built from source here; tremor is built above on
	# every platform.
	add_subdirectory(dependencies/libogg libogg)

	# src/sound/OggStream.cpp includes ogg/ogg.h. The SDL backend reaches
	# <SDL.h> through the SDL2 target's PUBLIC include directories, so the
	# retired Android OpenAL header tree is not needed.
	target_include_directories(oxygine-sound PRIVATE
		dependencies/libogg/include)

	# This module's own translation units reach the framework headers through
	# this `..` spelling, so a PRIVATE directory is enough; BEFORE puts it ahead
	# of the inherited collapsed directory. Changing the spelling changes the
	# path clang records for the header (`__FILE__` and debug info), not the
	# code.
	target_include_directories(oxygine-sound BEFORE PRIVATE
		"${CMAKE_CURRENT_SOURCE_DIR}/../oxygine-framework/oxygine/src")
	target_include_directories(oxygine-sound BEFORE PRIVATE
		"${CMAKE_CURRENT_SOURCE_DIR}/../glm/")

	# libogg, SDL2 and tremor belong to this module: its sources include
	# ogg/ogg.h, call into both audio libraries and open the SDL device. They
	# are named here, by the module whose own sources reference them, PUBLIC
	# because a static target's link dependency reaches its consumers whether
	# it is written PUBLIC or PRIVATE, and selectively rather than whole.
	# dl and log are the platform libraries ndk-build exported. OpenSLES is
	# gone with the oal sources: the SDL backend does not touch it.
	target_link_libraries(oxygine-sound PUBLIC libogg tremor SDL2 dl log)

elseif(IOS)
	# The iOS project compiles the OAL and null engines, and SoundHandle.cpp,
	# which is an empty namespace and adds no symbol. Its two third-party audio
	# dependencies are compiled into the same archive there; here they stay the
	# targets that already own those sources -- libogg, created for this
	# platform, and tremor, created above on every platform -- so the same
	# objects reach the link without a second copy of the file lists. The OAL
	# backend reaches the AL symbols through OpenAL.framework at the app link;
	# a static archive does not consume them here, matching the Xcode target,
	# whose Frameworks phase is empty.
	add_subdirectory(dependencies/libogg libogg)
	target_sources(oxygine-sound PRIVATE src/sound/SoundHandle.cpp)
	target_compile_definitions(oxygine-sound PRIVATE OXYGINE_SOUND=1)
	target_compile_definitions(oxygine-sound INTERFACE OXYGINE_SOUND=1)
	target_link_libraries(oxygine-sound PUBLIC libogg tremor)

else(EMSCRIPTEN)
	if (${CMAKE_SYSTEM_NAME} MATCHES "Linux")

		target_link_libraries(oxygine-sound PUBLIC -lopenal tremor -logg)

	else()

		set(LIBOGG libogg_static)

		if (MSVC)
			if(NOT (MSVC_VERSION LESS 1900))
				set(LIBOGG ${LIBOGG}_vs2013)
			endif()
		endif()

		target_link_libraries(oxygine-sound PUBLIC
			${CMAKE_CURRENT_SOURCE_DIR}/libs/win32/OpenAL32.lib
			${CMAKE_CURRENT_SOURCE_DIR}/libs/win32/${LIBOGG}.lib
			tremor
			-lopenal
			-logg)

	endif()
endif(EMSCRIPTEN)



# PUBLIC explicitly: the plain signature also means PUBLIC, and a target linked
# with the keyword signature cannot also be linked with the plain one.
target_link_libraries(oxygine-sound PUBLIC oxygine-framework)


# The only include directory a consumer sees, carried as a usage requirement.
target_include_directories(oxygine-sound PUBLIC src)
# Header directories the library's own sources compile against. They are
# implementation details of oxygine-sound, so they stay PRIVATE.
target_include_directories(oxygine-sound PRIVATE
	dependencies/tremor/Tremor
	dependencies/libogg/include)
# Desktop OpenAL headers. Android compiles the SDL backend instead, and
# Emscripten takes them from emcc's port.
if(NOT ANDROID AND NOT EMSCRIPTEN)
	target_include_directories(oxygine-sound PRIVATE dependencies/openal/include)
endif()
