# MatchGame

A small Windows desktop memory game built with WPF. The player reveals emoji tiles, finds eight matching pairs, and tries to complete the board as the timer runs.

## Features

- A shuffled board with eight emoji pairs.
- A timer displayed in tenths of a second.
- Matched tiles remain hidden; unmatched selections are revealed again.
- Click the timer after finding all pairs to start another round.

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

This is a small learning project. Its game logic and interface are implemented in the WPF window; the repository does not include a published installer or release.

## License

No `LICENSE` file was found in the repository. Do not assume reuse rights without permission from the repository owner.
