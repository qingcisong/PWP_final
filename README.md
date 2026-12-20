# PWP robot car (final version)

Code for my PWP class robot car. It runs on a Raspberry Pi, follows a taped road using a camera, and can be controlled from a web page.

- `apiserver.py`: Flask server for the video stream and the controls
- `automation.py`: decides what the car does, like exploring, following the lane, and stopping
- `motor_steering.py` and `Motordriver.py`: turn the steering value into motor speeds
- `obstacle.py`: drives around an obstacle
- `calibrate.py`: tunes the turning and forward settings

The lane detection code is in my `parallel` and `automation-milestone1` repos.
