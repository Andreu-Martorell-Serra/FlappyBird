# Flappy Bird

A Flappy Bird-style game built with **Godot Engine 4.7.2** and **GDScript**.

## Play

Download a packaged build from the [GitHub Releases](https://github.com/Andreu-Martorell-Serra/FlappyBird/releases) page:

- **Windows:** Extract the release archive and run `windows/Flappy Bird.exe`.
- **Linux:** Extract the release archive and run `linux/Flappy Bird.x86_64`. If needed, make it executable with `chmod +x "linux/Flappy Bird.x86_64"`.
- **Web:** Extract the release archive and serve its `web/` directory over HTTP; for example, run `python3 -m http.server` from that directory, then open `Flappy Bird.html`.

## Controls

- **Left mouse button:** Start the game or flap while playing.
- Avoid the pipes and earn the highest score you can.
- Select the restart button after a game over to play again.

## Run from source

1. Install **Godot Engine 4.7.2**.
2. Clone this repository:

   ```sh
   git clone https://github.com/Andreu-Martorell-Serra/FlappyBird.git
   ```

3. Open `project.godot` in Godot.
4. Press **F6** to run the main scene or **F5** to run the project.

## Export builds

The export presets are configured for Linux, Windows Desktop, and Web. Install the matching Godot export templates, then export from **Project > Export**. Build output is written to `Games/`, which is intentionally excluded from Git so release archives and binaries are not included in the source repository.

## Project structure

- `flappy_bird_assets/` — Game textures and sprites.
- `scenes/` — Godot scenes.
- `scripts/` — GDScript game logic.

## License

See [LICENSE](LICENSE).
