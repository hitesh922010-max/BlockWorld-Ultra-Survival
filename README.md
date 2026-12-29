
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

      - name: Check ZIP file
        run: |
          ls -la
          test -f BlockWorld_Ultra_Survival_Starter.zip

      - name: Extract game project
        run: |
          unzip -q BlockWorld_Ultra_Survival_Starter.zip -d game
          find game -name project.godot
          
