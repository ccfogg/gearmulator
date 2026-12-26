cmake_minimum_required(VERSION 3.15)

project(novaJucePlugin VERSION ${CMAKE_PROJECT_VERSION}) 

set(SOURCES
	novaController.cpp
	novaController.h
	novaControlPresets.cpp
	novaControlPresets.h
	novaEditor.cpp
	novaEditor.h
	novaLcd.cpp
	novaLcd.h
	novaModMatrix.cpp
	novaModMatrix.h
	novaPartButton.cpp
	novaPartButton.h
	novaParts.cpp
	novaParts.h
	novaPatchManager.cpp
	novaPatchManager.h
	novaPluginEditorState.cpp
	novaPluginEditorState.h
	novaPluginProcessor.cpp
	novaPluginProcessor.h

	skins/sn2Default/sn2default.rml
	skins/sn2Default/sn2default.rcss

	parameterDescriptions_nova.json
)

# Auto-convert sn2knob.png -> sn2knob.rcss + sn2knob_page0.png. knobConverter is a Windows-only host
# tool (see juceRmlPlugin); on other platforms the committed sn2knob.rcss/sn2knob_page0.png are used.
if(TARGET knobConverter)
	set(SN2KNOB_INPUT ${CMAKE_CURRENT_SOURCE_DIR}/skins/sn2Default/sn2knob.png)
	set(SN2KNOB_RCSS ${CMAKE_CURRENT_SOURCE_DIR}/skins/sn2Default/sn2knob.rcss)
	set(SN2KNOB_PAGE ${CMAKE_CURRENT_SOURCE_DIR}/skins/sn2Default/sn2knob_page0.png)

	add_custom_command(
		OUTPUT ${SN2KNOB_RCSS} ${SN2KNOB_PAGE}
		COMMAND $<TARGET_FILE:knobConverter> sn2knob.png
		DEPENDS ${SN2KNOB_INPUT} knobConverter
		WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/skins/sn2Default
		COMMENT "Converting sn2knob.png -> sn2knob.rcss + sn2knob_page0.png"
	)

	add_custom_target(sn2knob_convert DEPENDS ${SN2KNOB_RCSS} ${SN2KNOB_PAGE})
endif()

SET(ASSETS "parameterDescriptions_nova.json")

addSkin("BlueGiant" "sn2default" "skins/sn2Default" "sn2default.rml")

buildSkinHeader()

juce_add_binary_data(novaJucePlugin_BinaryData SOURCES ${ASSETS} ${ASSETS_SKINS})

option(gearmulator_NOVA_MIDI_TEST "Give the BlueGiant MIDI test build a separate plug-in identity" OFF)
option(gearmulator_NOVA_BLUEGIANT_II "Build the BlueGiant II instrument with the MIDI test class ID" OFF)
if(gearmulator_NOVA_BLUEGIANT_II)
	createJucePlugin(novaJucePlugin "BlueGiant II" TRUE "Bmt1" novaJucePlugin_BinaryData novaLib novaLib/novadevice.h nova::Device)
else()
	set(novaProductName "BlueGiant")
	set(novaSynthCode "Ts2s")
	set(novaEffectCode "Ts2f")
	if(gearmulator_NOVA_MIDI_TEST)
		set(novaProductName "BlueGiant-MIDI-Test")
		set(novaSynthCode "Bmt1")
		set(novaEffectCode "Bmtf")
	endif()
	createJucePluginWithFX(novaJucePlugin "${novaProductName}" "${novaSynthCode}" "${novaEffectCode}" novaJucePlugin_BinaryData novaLib novaLib/novadevice.h nova::Device)
endif()
if(APPLE AND (gearmulator_NOVA_MIDI_TEST OR gearmulator_NOVA_BLUEGIANT_II) AND TARGET novaJucePlugin_VST3)
	# Seal the bundle after JUCE has generated the VST3 manifest.
	add_custom_command(TARGET novaJucePlugin_VST3 POST_BUILD
		COMMAND /usr/bin/codesign --force --sign - "$<TARGET_BUNDLE_DIR:novaJucePlugin_VST3>"
		VERBATIM)
endif()
if(TARGET sn2knob_convert)
	add_dependencies(novaJucePlugin_BinaryData sn2knob_convert)
endif()
