## Introduction
In this guide, we will walk through setting up a cross-compilation environment using GitHub Actions and a prebuilt Docker image.
This setup is particularly useful for building projects for different architectures, such as ARM64, on GitHub's CI/CD platform.
We will cover the necessary CI configuration, Docker image preparation, and a shell script to automate artifact download and setup.


## Prerequisites
- A GitHub repository with your project source code.
- Basic knowledge of GitHub Actions and Docker.
- A prebuilt Docker image for cross-compilation.

## GitHub Actions Configuration
First, we will set up a GitHub Actions workflow to build our project using a prebuilt Docker image.

## Step 1: Create a GitHub Actions Workflow File
Create a .github/workflows/build.yml file in your repository with the following content:

``` bash
name: Build Project with Prebuilt Docker Image

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout repository
      uses: actions/checkout@v2

    - name: Set up QEMU
      uses: docker/setup-qemu-action@v2

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v2

    - name: Pull Docker image
      run: docker pull sejokim/qt_cross:latest

    - name: Ensure correct capitalization of CMakeLists.txt
      run: |
        docker run --rm --platform linux/arm64 -v ${{ github.workspace }}:/project -w /project sejokim/qt_cross:latest /bin/bash -c "
          if [ -f /project/CmakeLists.txt ]; then
            mv /project/CmakeLists.txt /project/CMakeLists.txt
          fi
        "

    - name: Build project inside Docker container
      run: |
        docker run --rm --platform linux/arm64 -v ${{ github.workspace }}:/project -w /project sejokim/qt_cross:latest /bin/bash -c "
          mkdir -p build && \
          find /project -mindepth 1 -maxdepth 1 ! -name build -exec cp -r {} build/ \; && \
          echo 'Contents of /project/build after copy:' && \
          ls -la /project/build && \
          echo 'Checking for CMakeLists.txt in build directory:' && \
          ls -l /project/build/CMakeLists.txt && \
          cd build && \
          cmake . && \
          make && \
          cp InstrumentCluster /project/
          ldd InstrumentCluster
        "

    - name: Upload build artifacts
      uses: actions/upload-artifact@v2
      with:
        name: build-artifacts
        path: build/InstrumentCluster
```

## Step 2: Explanation of the Workflow Steps
- Checkout repository: This step checks out your repository code to the runner.
- Set up QEMU: Sets up QEMU to enable cross-platform builds.
- Set up Docker Buildx: Sets up Docker Buildx, a builder instance for multi-platform builds.
- Pull Docker image: Pulls the prebuilt Docker image (sejokim/qt_cross:latest).
- Ensure correct capitalization of CMakeLists.txt: Ensures CMakeLists.txt is correctly capitalized.
- Build project inside Docker container: Runs the build process inside the Docker container.
- Upload build artifacts: Uploads the build artifacts to GitHub.
- Docker Image Preparation
- The Docker image (sejokim/qt_cross) is based on balenalib/raspberrypi4-64-debian:latest and includes the necessary dependencies for building Qt applications.


Here's the Dockerfile used to create the image:
```Dockerfile
FROM balenalib/raspberrypi4-64-debian:latest

RUN apt-get update && apt-get install -y \
    build-essential \
    qt5-qmake \
    qtbase5-dev \
    qtbase5-dev-tools \
    qtdeclarative5-dev \
    qttools5-dev-tools \
    qtchooser \
    libqt5opengl5-dev \
    libqt5svg5-dev \
    libqt5multimedia5-plugins \
    libqt5multimedia5 \
    libqt5multimediawidgets5 \
    libqt5x11extras5-dev \
    libegl1-mesa-dev \
    libgles2-mesa-dev \
    libgl1-mesa-dev \
    libglu1-mesa-dev \
    qtmultimedia5-dev \
    qtbase5-private-dev \
    cmake \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /project

```

## Artifact Download Script
To automate the download and setup of build artifacts on your target device, use the following shell script:

``` bash
#!/bin/bash

# Variables
GITHUB_USER="sejoonkimmm"
GITHUB_REPO="Car-instrument"
GITHUB_TOKEN="YOURGITHUBTOKEN"
ARTIFACT_NAME="build-artifacts"
DOWNLOAD_DIR="/home/team5/artifacts"
TMP_DIR="/tmp/github_artifacts"

# Create necessary directories
mkdir -p $DOWNLOAD_DIR
mkdir -p $TMP_DIR

# Get the latest successful workflow run ID for the main branch
workflow_run_id=$(curl -s -H "Authorization: token $GITHUB_TOKEN" \
  "https://api.github.com/repos/$GITHUB_USER/$GITHUB_REPO/actions/runs?branch=main&status=success" \
  | jq -r '.workflow_runs[0].id')

# Check if the workflow_run_id is null or empty
if [ -z "$workflow_run_id" ]; then
  echo "Error: Failed to fetch workflow run ID."
  exit 1
fi

# Get the artifact download URL
artifact_url=$(curl -s -H "Authorization: token $GITHUB_TOKEN" \
  "https://api.github.com/repos/$GITHUB_USER/$GITHUB_REPO/actions/runs/$workflow_run_id/artifacts" \
  | jq -r --arg ARTIFACT_NAME "$ARTIFACT_NAME" '.artifacts[] | select(.name == $ARTIFACT_NAME) | .archive_download_url')

# Check if the artifact_url is null or empty
if [ -z "$artifact_url" ]; then
  echo "Error: Failed to fetch artifact URL."
  exit 1
fi

# Download the artifact
curl -L -H "Authorization: token $GITHUB_TOKEN" -o $TMP_DIR/${ARTIFACT_NAME}.zip $artifact_url

# Check if the artifact was downloaded
if [ ! -f "$TMP_DIR/${ARTIFACT_NAME}.zip" ]; then
  echo "Error: Failed to download artifact."
  exit 1
fi

# Remove old artifacts
rm -rf $DOWNLOAD_DIR/*

unzip -o $TMP_DIR/${ARTIFACT_NAME}.zip -d $DOWNLOAD_DIR

# List contents of the download directory
echo "Contents of $DOWNLOAD_DIR:"
ls -la $DOWNLOAD_DIR

# Set execute permission for InstrumentCluster
if [ -f "$DOWNLOAD_DIR/InstrumentCluster" ]; then
  chmod +x $DOWNLOAD_DIR/InstrumentCluster
  echo "Execute permission set for InstrumentCluster"
else
  echo "Warning: InstrumentCluster executable not found in the artifacts."
fi

# Check for QML files
if ls $DOWNLOAD_DIR/*.qml 1> /dev/null 2>&1; then
  echo "QML files found in the artifacts:"
  ls $DOWNLOAD_DIR/*.qml
else
  echo "Warning: QML files not found in the artifacts."
fi

# Check for QRC files
if ls $DOWNLOAD_DIR/*.qrc 1> /dev/null 2>&1; then
  echo "QRC files found in the artifacts:"
  ls $DOWNLOAD_DIR/*.qrc
else
  echo "Warning: QRC files not found in the artifacts."
fi

# Ensure QML files are in the correct location
if [ -f "$DOWNLOAD_DIR/main.qml" ]; then
  echo "QML files found in the artifacts."
else
  echo "Warning: QML files not found in the artifacts."
fi

# Clean up temporary files
rm -rf $TMP_DIR

echo "Artifacts updated successfully."

```

## Step 3: Explanation of the Shell Script
- Variables: Defines necessary variables such as GitHub user, repository name, artifact name, and directories.
- Create necessary directories: Ensures the required directories exist.
- Get the latest successful workflow run ID: Fetches the latest successful workflow run ID for the main branch.
- Get the artifact download URL: Retrieves the download URL for the artifact.
- Download the artifact: Downloads the artifact using the URL.
- Remove old artifacts: Cleans up any existing artifacts.
- Unzip the new artifact: Unzips the downloaded artifact to the specified directory.
- Clean up temporary files: Removes temporary files.
- Set executable permission: Makes the downloaded artifact executable.
- Print success message: Indicates successful update of artifacts.

## Conclusion
By following this guide, you have successfully configured a cross-compilation environment on GitHub Actions using a prebuilt Docker image. This setup streamlines the build process and ensures that your projects can be built for different architectures seamlessly. The provided shell script further automates the download and setup of build artifacts, making it easier to deploy your applications.