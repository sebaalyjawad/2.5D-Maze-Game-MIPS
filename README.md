# 2.5D MIPS Raycaster Maze Game

A retro-style 2.5D maze exploration game developed in MIPS Assembly. Players navigate a maze, solve trivia questions to unlock doors, and aim for the victory location using a custom-built raycasting engine.

## Demo Video

[![Watch the Demo](https://i9.ytimg.com/vi_webp/REeo--Qr-0s/mq1.webp?sqp=CKD32M8G-oaymwEmCMACELQB8quKqQMa8AEB-AH-CYACmAWKAgwIABABGH8gEygUMA8=&rs=AOn4CLCkS1DNpuFTYt6jXBQ64IJ6tXuQ1Q)](https://youtu.be/REeo--Qr-0s)

## Author

* **Jawad AlSebaaly** 

## Game Overview

The game consists of a maze where the objective is to escape and gain freedom.

* **Navigation**: Players navigate through a 2D map environment projected into 2.5D .
* **Doors**: Yellow-colored doors block progress [cite: 54]. Approaching them triggers a question .
* **Mechanics**: Providing the correct answer opens the door; an incorrect answer results in a "Game Over" screen 
* **Victory**: The player wins by reaching the victory location, represented by the value '7' in the map array .

## Technical Features

### Engine & Rendering

* **Raycasting**: Implemented using the DDA (Digital Differential Analyzer) algorithm to create a 2.5D perspective.
* **Optimized Graphics**: Instead of clearing the entire screen for every move, the engine draws over the previous bitmap state It renders walls, floors, and ceilings simultaneously to maintain centering and improve performance.
* **Map System**: The map is represented by a 2D array :
  * `0`: Walkable space .
  * `1`: Walls .
  * `7`: Victory location .
  * `Negative values`: Doors, where the absolute value corresponds to a specific door ID used to retrieve trivia questions .

### Mathematical Optimization

* **Fixed-Point Arithmetic**: To maximize performance and avoid slower coprocessor calculations, the project utilizes **Q16.16 fixed-point arithmetic** .
  * The most significant 16 bits represent the decimal part, while the remaining 16 bits represent the fractional part .
  * Values are converted to Q16.16 format by shifting left by 16 bits (e.g., 5 -> 5 * 2^16) .
* **Overflow Prevention**: The engine uses `mult` to store results in `HI` and `LO` registers and employs `addu`, `subu`, and `divu` instructions .
* **Trigonometry**: Sine and cosine values were initially calculated using Taylor series . This was later optimized by rotating at a constant rate of 5 degrees to reduce instruction overhead .

## Tools Used

* **Custom Python Script**: Used to generate a 2D MIPS array from an image .
* **PIL (Pillow)**: Utilized for processing and resizing images .
* **AI**: Used to generate the initial 64x64 map array, which was then manually adjusted .
* **C++**: The logic was initially implemented in C++ (without external libraries) to establish a solid foundation before porting to Assembly .

## Resources & Theory

* [Raycasting Tutorial by Permadi](https://permadi.com/1996/05/ray-casting-tutorial-table-of-contents/) 
* [Fixed Point Arithmetic Concepts](https://youtu.be/ilphJl-0v54) 
* [MMIO Connection Guide](https://youtu.be/Wyx5wUXG-10) 
