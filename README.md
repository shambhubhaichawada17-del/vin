# 🚂 Train Simulator Classic

A comprehensive 3D realistic train simulator game built with **Unity & C#**. Experience authentic train operation with realistic physics, multiple locomotives, and challenging routes.

## 📋 Features

### Core Gameplay
- 🚂 **Realistic Train Physics** - Acceleration, braking, momentum, weight distribution
- 🛤️ **Track System** - Multiple routes with signals, switches, and stations
- 🚃 **Multiple Locomotives** - Different train types with unique characteristics
- 🎮 **Cabin Controls** - Throttle, brake lever, dynamic brake, sand system
- 📊 **Gauges & Displays** - Speedometer, fuel/steam pressure, brake pressure, time
- 🎥 **Multiple Views** - Cabin view, chase camera, track view, map view

### Advanced Systems
- 🌦️ **Weather System** - Rain, fog, wind effects on traction
- 🚨 **Signal System** - Automatic block signals, semaphores, speed restrictions
- 🎯 **Mission System** - Scheduled routes with timing requirements
- 🔊 **Audio System** - Engine sounds, horn, brake sounds, ambient audio
- 💾 **Savegame System** - Save/load game progress
- 🌃 **Day/Night Cycle** - Dynamic lighting and visibility

## 🎯 Project Structure

```
Assets/
├── Scripts/
│   ├── Train/
│   │   ├── TrainController.cs
│   │   ├── TrainPhysics.cs
│   │   ├── Locomotive.cs
│   │   └── TrainCar.cs
│   ├── Track/
│   │   ├── TrackManager.cs
│   │   ├── RailSegment.cs
│   │   └── SignalSystem.cs
│   ├── Controls/
│   │   ├── InputManager.cs
│   │   ├── ThrottleController.cs
│   │   └── BrakeController.cs
│   ├── UI/
│   │   ├── CabinUI.cs
│   │   ├── Speedometer.cs
│   │   └── GaugeManager.cs
│   ├── Gameplay/
│   │   ├── MissionManager.cs
│   │   ├── StationManager.cs
│   │   └── RouteManager.cs
│   └── Managers/
│       ├── GameManager.cs
│       ├── AudioManager.cs
│       └── SaveLoadManager.cs
├── Prefabs/
│   ├── Locomotives/
│   ├── TrainCars/
│   ├── Tracks/
│   └── Stations/
├── Scenes/
│   ├── MainMenu.unity
│   ├── TrainCabin.unity
│   ├── Route01_DemoRoute.unity
│   └── Route02_MountainPass.unity
├── Materials/
├── Models/
├── Sounds/
├── Music/
└── UI/

Documentation/
├── GameDesign.md
├── PhysicsSystem.md
├── ControlsGuide.md
└── DeveloperGuide.md

ProjectSettings/
