# lowchug_dsp: the plugin-independent DSP core. Depends only on the C++
# standard library and the (header-only, MIT) Signalsmith libraries.

add_library(lowchug_dsp STATIC
    Detuner.cpp
    PitchDetector.cpp
    engines/GranularEngine.cpp
    engines/PhaseVocoderEngine.cpp
    engines/SignalsmithEngine.cpp)

target_include_directories(lowchug_dsp PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/..)
target_link_libraries(lowchug_dsp PRIVATE signalsmith-stretch signalsmith-linear)
target_compile_features(lowchug_dsp PUBLIC cxx_std_20)

# The plugin is a shared library, so the DSP code linked into it must be
# position-independent.
set_target_properties(lowchug_dsp PROPERTIES POSITION_INDEPENDENT_CODE ON)

if(MSVC)
    target_compile_options(lowchug_dsp PRIVATE /W4)
else()
    target_compile_options(lowchug_dsp PRIVATE -Wall -Wextra -Wshadow)
endif()

# Plain complex arithmetic. By default GCC and Clang follow C99 Annex G: every
# std::complex multiply checks its result for NaN and, if so, calls a library
# routine (__mulsc3) to recover infinities. That check keeps the engine's
# per-bin loops (region shifting, the partial model's lobes) from being
# vectorized: region shifting ran about 10x slower with it. The engine never
# has infinities to recover (non-finite input is zeroed on the way in), and
# for finite values the result is the same plain formula, so the output is
# bit-identical. MSVC's std::complex has no such check.
#
# A function, so every target that compiles the engine sources (the profiler's
# and the checked tests' own copies too) builds them the same way.
include(CheckCXXCompilerFlag)
if(NOT MSVC)
    check_cxx_compiler_flag(-fcx-limited-range LOWCHUG_HAS_CX_LIMITED_RANGE)
endif()

function(lowchug_use_plain_complex_math target)
    if(LOWCHUG_HAS_CX_LIMITED_RANGE)
        target_compile_options(${target} PRIVATE -fcx-limited-range)
    endif()
endfunction()

lowchug_use_plain_complex_math(lowchug_dsp)
