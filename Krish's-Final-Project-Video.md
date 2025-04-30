# Overview

This page provides an overview of Krish's contribution to the AESD Final Project

# Video Outline

See <TODO: insert link to video>

The video demonstrates:

* Project Description
* System Overview
* How is server back end setup?
* How is the server front end setup? 
* How is server initialized? 
* How is buildroot image setup? 
* Functional demonstration

# Challenges
My most difficult challenge when implementing this project were:
* One of the most challenging aspects of the project was developing a web-based GUI using Flask, along with HTML, CSS, and JavaScript. I had to learn the Flask framework and understand the communication flow between the frontend and backend.

* I then implemented a state machine to manage the Pomodoro timer states, enabling play, pause, and reset functionalities.

* After completing the server, I packaged it for deployment using Python’s packaging infrastructure to make it installable using Buildroot python package infrastructure. Integrating the correct Flask version proved difficult due to dependency issues, which I resolved by upgrading to a newer Buildroot release.

* The final challenge involved configuring the Buildroot image for hardware deployment. This included enabling Wi-Fi support, integrating I2C and GPIO drivers, and setting up an initialization script to launch the Flask server at boot.

# Lessons Learned
The most important topics I learned from this project were:
* Developing the server on the development machine rather than directly on the target hardware made the development process more straightforward. It allowed for thorough testing and debugging before deployment. 
* Buildroot offers robust support for Python packages, many commonly used packages can be easily integrated through the menuconfig.
* Installing custom Python packages using Buildroot’s Python packaging infrastructure is straightforward once I had packaged the server using a pyproject.toml file using setuptools.
* The Buildroot documentation was very helpful, my problems were resolved by reviewing the documentation.
* Using Flask to create the backend for the server was very simple and fast to get up and running. 