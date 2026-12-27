# Breakout with SFML

Move the paddle to keep the ball in play and clear the bricks above it. Built in C++ with SFML.

![Breakout gameplay](Screenshot.png)

## Controls

| Input | Action |
| --- | --- |
| ← / → | Move the paddle |
| Space | Launch the ball |
| Esc | Pause |
| Enter | Resume |

## Build on Windows

1. Open [SFML.sln](SFML/SFML.sln) in Visual Studio with the C++ desktop workload and MSVC v142 toolset installed.
2. Select **Debug** and **x64**. This configuration looks for SFML headers in `Dependencies/include` and libraries in `Dependencies/libs`.
3. Build the solution. Run the executable from `Dependencies/bin` so the game can find its assets.

If textures are missing when debugging, set **Project Properties → Debugging → Working Directory** to `$(TargetDir)`.

## Explore the code

[game.cpp](SFML/SFML/game.cpp) handles input and play states. Follow the ball and paddle logic in [ball.cpp](SFML/SFML/ball.cpp) and [paddle.cpp](SFML/SFML/paddle.cpp).

See also [Spacewar with SFML](https://github.com/Hexstride/sfml-spacewar).
