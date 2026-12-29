
name: BlockWorld Project Setup

on:
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  prepare:
    runs-on: ubuntu-latest

    steps:
      - name: Download repository
        uses: actions/checkout@v4

      - name: Extract game project
        run: |
          unzip -q BlockWorld_Ultra_Survival_Starter.zip -d game
          test -f game/project.godot
          echo "BlockWorld project extracted successfully!"

      - name: Upload extracted project
        uses: actions/upload-artifact@v4
        with:
          name: BlockWorld-Game-Project
          path: game/

