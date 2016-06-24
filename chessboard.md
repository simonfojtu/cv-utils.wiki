# draw_chessboard.py

OpenCV contains support for easy camera calibration from a known chessboard pattern (and circles pattern as well).
See tutorial here [[http://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_calib3d/py_calibration/py_calibration.html]].
It is also possible to estimate camera pose from image of the calibration pattern.
This assumes that the whole pattern is visible in the image and that there is only one such pattern.
This implies one main constraint: the pattern always needs to stay in the field of view of the camera.
One possibility is to have bigger calibration grid with a way to uniquely determine what part of the grid is currently visible in the image.
This is where this script comes into play.
It generates a classic chessboard pattern and draws circles (of inverse colour) into some squares of the grid.
Then every square subset of the grid uniquely determines the position with respect to the whole grid.

For example, to generate a chessboard pattern with 4 rows, 10 columns and overlay it with a circle pattern, where every 3x3 matrix is unique and rotation invariant, we can have the following pattern: 

`./draw_chessboard.py -r 4 -c 10 -p3`

[[https://github.com/simonfojtu/cv-utils/wiki/chessboard.png|alt=chessboard]]

# draw_circleboard.py
Since it is simpler and more precise to detect circles than determine position of square corners, there is a script to generate circle board with white dots inside, similarly to the chessboard. Sample output is here:

`./draw_circleboard.py -r 4 -c 10 -p3`

[[https://github.com/simonfojtu/cv-utils/wiki/circleboard.png|alt=circleboard]]