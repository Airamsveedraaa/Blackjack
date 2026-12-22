cmake_minimum_required(VERSION 3.23)
project(Blackjack)

set(CMAKE_CXX_STANDARD 20)

# Buscar SFML 3.0
find_package(SFML 3 COMPONENTS Graphics Window System  Audio REQUIRED)

include_directories(include)

# Ejecutable de CONSOLA (tu juego actual)
add_executable(Blackjack_Console
        main.cpp
        src/Card.cpp
        src/Deck.cpp
        src/Player.cpp
        src/Dealer.cpp
        src/Game.cpp
        include/Deck.h
        include/Player.h
        include/Dealer.h
        include/Game.h
        include/Comun.h
        include/Card.h
)

# Ejecutable GUI
add_executable(Blackjack_GUI
        main_gui.cpp
        src/BlackjackGUI.cpp
        src/Card.cpp
        src/Deck.cpp
        src/Player.cpp
        src/Dealer.cpp
        src/Game.cpp
        include/BlackjackGUI.h
)

add_custom_command(
       TARGET Blackjack_GUI
        POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_directory ${CMAKE_SOURCE_DIR}/assets $<TARGET_FILE_DIR:Blackjack_GUI>/assets
)

# Linkear SFML 3 al ejecutable GUI
target_link_libraries(Blackjack_GUI SFML::Graphics SFML::Window SFML::System SFML::Audio)

# Tests de la logica del juego (sin SFML)
add_executable(Blackjack_Tests
        tests/test_game.cpp
        src/Card.cpp
        src/Deck.cpp
        src/Player.cpp
        src/Dealer.cpp
        src/Game.cpp
)

enable_testing()
add_test(NAME game_tests COMMAND Blackjack_Tests)
