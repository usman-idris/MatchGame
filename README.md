# MatchGame

A small Windows desktop emoji-matching exercise built with WPF. The board contains eight pairs and a timer.

## How the current game works

- Starting a round places all 16 emojis face-up on the board and starts the timer.
- Clicking a tile hides it. The next selected tile is compared with the first.
- If the emojis match, the second tile is hidden and the match count advances.
- If they do not match, the first tile is shown again; the second remains visible.
- After eight matches, the timer stops. Click the timer text to start another round.

This behavior is based on the current source code and differs from a conventional face-down memory game.

## Technology

- C#
- WPF
- .NET Core 3.1 (`netcoreapp3.1`)

## Run locally

This project requires Windows and a compatible .NET Core 3.1 SDK with WPF support.

1. Open `MatchGame.sln` in Visual Studio on Windows.
2. Restore the project if prompted.
3. Select the `MatchGame` startup project and run it.

No build or run was performed during this documentation review.

## Project structure

```text
MatchGame.sln
MatchGame/
  MatchGame.csproj
  App.xaml
  MainWindow.xaml
  MainWindow.xaml.cs
```

## Current status

This is a small learning project. The repository does not include a published installer or release.

## License

No `LICENSE` file was found in the repository. Do not assume reuse rights without permission from the repository owner.
