# Calculator (WinForms)

A desktop calculator with four modes, modelled on the Windows calculator. I built it in August 2018 while studying C# in the Software Development course at STEP IT Academy (Baku).

## Features

- **Standard mode:** arithmetic, memory (MC, MR, MS, M+, M−), backspace and CE, and keyboard input
- **Scientific mode:** sin, cos, tan, ln, log, x², x³, √x, 10ˣ, x!, Exp and π
- **Programmer mode:** conversion between BIN, OCT, DEC and HEX
- **Statistics mode:** a list of values with average, sum and sum of squares
- Resizable windows for the Programmer and Statistics modes
- Settings window where you choose the interface language; menu labels are translated through the Yandex Translate API

## Tech stack

C#, Windows Forms, .NET Framework 4.6.1, Newtonsoft.Json

## Project structure

| File | Purpose |
|---|---|
| `FormStandart.cs` | standard calculator |
| `FormScientific.cs` | scientific calculator |
| `FormProgrammer.cs` | number systems |
| `FormStatistics.cs` | statistics mode |
| `FormSettings.cs` | interface language |
| `Calc.cs`, `Options.cs` | shared calculation logic and settings |

## How to run

1. Open `CalculatorWinForms.sln` in Visual Studio.
2. Restore NuGet packages.
3. Press F5.

## Status

This is a learning project from 2018 and is no longer maintained. The interface translation relies on Yandex Translate API v1.5, which has since been shut down, so the interface stays in English. The calculator itself works without internet.
