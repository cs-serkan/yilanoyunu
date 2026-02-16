🐍 Pro Snake Simulation (C#)
A high-performance, flicker-free Snake game built with C# Console Application. This project focuses on efficient rendering techniques and smooth gameplay loops.

🚀 Key Features
Optimized Rendering Engine: Unlike standard console games that use Console.Clear(), this version only updates changed pixels (head and tail), resulting in a flicker-free 60+ FPS experience.

Smart Difficulty Scaling: The game speed increases dynamically as the snake grows, providing a progressive challenge.

LINQ-Powered Collision Logic: Utilizes advanced LINQ queries for efficient self-collision and boundary detection.

Persistent High Scores: Features a built-in leaderboard system that saves and sorts player scores in a local text file.

Adaptive Coordinate System: Automatically detects console window boundaries to prevent "Out of Range" errors and ensures compatibility across different terminal sizes.

🛠 Technical Highlights
Language: C#

Framework: .NET 8.0

Core Concepts:

Game Loop Management: Precise timing control using DateTime and Thread.Sleep.

Data Structures: List<T> for body segment management and Queue logic for movement.

Input Handling: Non-blocking Console.KeyAvailable for responsive controls.

🎮 How to Play
Controls: Use the Arrow Keys (Up, Down, Left, Right) to navigate.

Objective: Eat the red food (O) to grow and increase your score.

Game Over: Avoid hitting the walls or your own tail!

Speed: The more you eat, the faster the snake moves.

📂 Project Structure
YilanParcasi.cs: Represents a single segment of the snake with X and Y coordinates.

Program.cs: Contains the main game loop, rendering logic, and score management.

🔧 Installation
Bash
# Clone the repository
git clone https://github.com/yourusername/ProSnakeGame.git

# Navigate to the project folder
cd ProSnakeGame

# Run the game
dotnet run
