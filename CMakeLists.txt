cmake_minimum_required(VERSION 3.16)

# 1. Qt 6 policies to ensure consistent resource paths
set(QT_POLICY_QTP0001 NEW)
set(QT_POLICY_QTP0004 NEW)

project(hyper-hiit VERSION 1.0.0 LANGUAGES CXX)
set(APP_VERSION_STR "1.0.0")
set(QML_COMPILER_EXTENSIONS ON)

# 2. Qt automatic tooling (required for Q_OBJECT)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 3. Find Qt 6 packages
find_package(Qt6 REQUIRED COMPONENTS Core Quick Sql LinguistTools Core5Compat)

# 4. List C++ sources (WITHOUT main.cpp)
set(PROJECT_SOURCES
    src/AchievementManager.h
    src/AchievementManager.cpp
    src/Badge.h
    src/Chronometer.h
    src/Chronometer.cpp
    src/DatabaseManager.h
    src/DatabaseManager.cpp
    src/DirectiveModel.h
    src/DirectiveModel.cpp
    src/MediaController.h
    src/MediaController.cpp
    src/ModuleModel.h
    src/ModuleModel.cpp
    src/ProtocolModel.h
    src/ProtocolModel.cpp
    src/SessionManager.h
    src/SessionManager.cpp
    src/SystemErrors.h
    src/SystemLog.h
    src/SystemManager.h
    src/SystemManager.cpp
)

# 5. Define the base executable (main.cpp only)
qt_add_executable(hyper-hiit main.cpp)

# 6. Register the QML module attached to the executable
# RESOURCE_PREFIX must match the path used to load the module in main.cpp
qt_add_qml_module(hyper-hiit
    URI org.aic.hyperhiit
    VERSION 1.0
    RESOURCE_PREFIX "/qt/qml"
    SOURCES ${PROJECT_SOURCES}
    QML_FILES
        ui/main.qml
        ui/Constants.qml
        # screens
        ui/views/Architect.qml
        ui/views/ArchitectForm.ui.qml
        ui/views/Briefing.qml
        ui/views/BriefingForm.ui.qml
        ui/views/Config.qml
        ui/views/ConfigForm.ui.qml
        ui/views/Dashboard.qml
        ui/views/DashboardForm.ui.qml
        ui/views/Protocol.qml
        ui/views/ProtocolForm.ui.qml
        ui/views/Summary.qml
        ui/views/SummaryForm.ui.qml
        # Visual components
        ui/components/AppHeader.ui.qml
        ui/components/ConfirmPopup.qml
        ui/components/ConfirmPopupView.ui.qml
        ui/components/DirectiveEditor.qml
        ui/components/DirectiveEditorView.ui.qml
        ui/components/ModuleEditor.qml
        ui/components/ModuleEditorView.ui.qml
        ui/components/NeonAccordion.ui.qml
        ui/components/NeonAchievement.ui.qml
        ui/components/NeonBadge.ui.qml
        ui/components/NeonButton.ui.qml
        ui/components/NeonCombo.ui.qml
        ui/components/NeonDial.ui.qml
        ui/components/NeonDirective.ui.qml
        ui/components/NeonEvolution.ui.qml
        ui/components/NeonFooter.ui.qml
        ui/components/NeonIcon.ui.qml
        ui/components/NeonIndicator.ui.qml
        ui/components/NeonMetadata.ui.qml
        ui/components/NeonPlayer.ui.qml
        ui/components/NeonProgress.ui.qml
        ui/components/NeonProtocol.ui.qml
        ui/components/NeonSelector.ui.qml
        ui/components/NeonSpinBox.ui.qml
        ui/components/NeonSubsystem.ui.qml
        ui/components/NeonSwitch.ui.qml
        ui/components/NeonText.ui.qml
        ui/components/NeonTextField.ui.qml
        ui/components/NeonTimer.ui.qml
        ui/components/NeonTitle.ui.qml
        ui/components/ProtocolEditorView.ui.qml
        ui/components/ProtocolEditor.qml
        ui/components/ProtocolList.ui.qml
        ui/components/SummaryList.ui.qml
    RESOURCES
        res/init_data.json
        res/init_data_ca_ES.json
        res/init_data_de_DE.json
        res/init_data_es_ES.json
        res/init_data_fr_FR.json
        res/init_data_it_IT.json
        res/init_data_pt_BR.json
        res/init_data_ru_RU.json
        authors.txt
        gpl3_header.txt
        LICENSE
        PRIVACY.md
        README.md
        ui/qmldir
        # assets
        ui/assets/fonts/Orbitron-VariableFont_wght.ttf
        ui/assets/fonts/OrbitronMono-Black.ttf
        ui/assets/fonts/lucide.ttf
        ui/assets/fonts/ShareTechMono-Regular.ttf
        # Documentation
        Documentation/ca/architecture-report.ca.md
        Documentation/ca/training-technical-manual.ca.md
        Documentation/es/github_prefixes.md
        Documentation/es/manual/user-manual.es.md
        Documentation/es/architecture-report.es.md
        Documentation/en/markdownFormat.md
        Documentation/en/architecture-report.md
        Documentation/en/manual/user-manual.md
)

# Translations
qt_add_translations(hyper-hiit
    TS_FILES
        i18n/hyper-hiit_es_ES.ts
        i18n/hyper-hiit_ca_ES.ts
        i18n/hyper-hiit_fr_FR.ts
        i18n/hyper-hiit_de_DE.ts
        i18n/hyper-hiit_pt_BR.ts
        i18n/hyper-hiit_it_IT.ts
        i18n/hyper-hiit_ru_RU.ts
        RESOURCE_PREFIX "/i18n"
)

# [SYNC_FIX] Make src/ directory headers visible to the QML registration generator
# This allows the auto-generated 'hyper-hiit_qmltyperegistrations.cpp'
# to find 'Chronometer.h' during the build process.
target_include_directories(hyper-hiit PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src
)

# 7. Compile definitions
target_compile_definitions(hyper-hiit PRIVATE APP_VERSION_STR="${APP_VERSION_STR}")

# 8. Link libraries
target_link_libraries(hyper-hiit PRIVATE
    Qt6::Core
    Qt6::Quick
    Qt6::Sql
    Qt6::Core5Compat
)

# 9. Platform-specific properties (Android and others)
set_target_properties(hyper-hiit PROPERTIES
    QT_ANDROID_PACKAGE_NAME "org.aic.hyperhiit"
    QT_ANDROID_PACKAGE_SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/android"
    MACOSX_BUNDLE TRUE
    WIN32_EXECUTABLE TRUE
)

# 10. Finalize the executable (generates the metadata required by QML)
qt_finalize_executable(hyper-hiit)
