COBOT-STYLE ROBOTIC CAMERA ARM v.2 - STL FILES
==============================================
Full article (in Italian): https://www.emgi.it/2026/12/24/braccio-robotico-stile-cobot-telecamera-raspberry-pi-v2/
Rotating base and electronics box (STL files of v.1): https://github.com/snckwf/robotic-camera-arm-raspberry-pi/tree/main/arm/stl
Last modified: 24/12/2026

One file per part, already oriented for printing (mm). Colour and material are at the end of the name:
_grey_PETG or _orange_PLAplus (PLA+). Print the repeated parts as many times as shown.

SETTINGS
--------
Slicer estimate made for an Anycubic Kobra 3 Max: 0.4 nozzle, 0.2 layer, 4 walls, 25% gyroid infill,
tree supports only where needed (45 degree threshold), automatic brim, textured PEI plate.
PETG: nozzle 225 C, bed 75 C.   PLA+: nozzle 205 C, bed 65 C.
Times and grams are slicer estimates, supports and brim included.

PARTS
-----
1 x 01_column_grey_PETG.stl   (tree supports; 3h 59m, 83.5 g each)
1 x 02_column_door_grey_PETG.stl   (tree supports; 25 min, 3.5 g each)
1 x 03_column_cover_ring_orange_PLAplus.stl   (no supports; 10 min, 3.6 g each)
1 x 04_column_cover_disc_grey_PETG.stl   (no supports; 20 min, 7.9 g each)
1 x 05_shoulder_drum_servo_side_grey_PETG.stl   (tree supports; 3h 07m, 57.0 g each)
1 x 06_shoulder_drum_rotating_grey_PETG.stl   (tree supports; 3h 55m, 71.1 g each)
1 x 07_shoulder_drum_608_side_grey_PETG.stl   (tree supports; 1h 05m, 24.2 g each)
1 x 08_upper_arm_tube_grey_PETG.stl   (tree supports; 1h 07m, 24.5 g each)
1 x 09_elbow_fork_grey_PETG.stl   (tree supports; 2h 26m, 41.9 g each)
1 x 10_elbow_drum_servo_side_grey_PETG.stl   (tree supports; 2h 07m, 43.8 g each)
1 x 11_elbow_drum_rotating_grey_PETG.stl   (tree supports; 3h 27m, 66.6 g each)
1 x 12_elbow_drum_608_side_grey_PETG.stl   (tree supports; 1h 01m, 21.8 g each)
1 x 13_forearm_grey_PETG.stl   (tree supports; 1h 19m, 27.3 g each)
1 x 14_head_fork_grey_PETG.stl   (tree supports; 1h 05m, 14.1 g each)
1 x 15_tilt_drum_servo_side_grey_PETG.stl   (tree supports; 43 min, 13.8 g each)
1 x 16_tilt_drum_pivot_side_grey_PETG.stl   (tree supports; 31 min, 10.2 g each)
1 x 17_wrist_cradle_grey_PETG.stl   (tree supports; 2h 08m, 31.2 g each)
1 x 18_wrist_bell_grey_PETG.stl   (tree supports; 31 min, 10.2 g each)
1 x 19_wrist_flange_orange_PLAplus.stl   (tree supports; 42 min, 12.8 g each)
4 x 20_joint_cover_ring_PRINT_4x_orange_PLAplus.stl   (no supports; 18 min, 7.0 g each)
4 x 21_joint_cover_disc_PRINT_4x_grey_PETG.stl   (no supports; 16 min, 6.4 g each)
2 x 22_tilt_cover_ring_PRINT_2x_orange_PLAplus.stl   (no supports; 8 min, 2.8 g each)
2 x 23_tilt_cover_disc_PRINT_2x_grey_PETG.stl   (no supports; 3 min, 1.3 g each)
3 x 24_joining_ring_PRINT_3x_orange_PLAplus.stl   (no supports; 7 min, 3.5 g each)
1 x 25_head_joining_ring_orange_PLAplus.stl   (no supports; 6 min, 1.4 g each)
2 x 26_roller_PRINT_2x_orange_PLAplus.stl   (no supports; 3 min, 0.3 g each)
2 x 27_thrust_washer_PRINT_2x_orange_PLAplus.stl   (no supports; 1 min, 0.2 g each)
1 x 28_spring_yoke_orange_PLAplus.stl   (no supports; 3 min, 0.6 g each)
1 x 29_camera_plate_cam_module_3_grey_PETG.stl   (tree supports; 34 min, 11.1 g each)
1 x 00_test_piece_608_seat_grey_PETG.stl   (tree supports; 19 min, 6.2 g each)

Grey PETG: 598 g, about 31 h, 25 parts
Orange PLA+: 64 g, about 3 h, 17 parts
Total: 662 g, about 34 h (test piece and camera plate included)

PRINTING NOTES
--------------
- First print 00_test_piece_608_seat with the same PETG and settings as the drums: the 608 bearing must go in
  with thumb pressure. If it is loose or does not fit, change the slicer XY compensation by 0.05 mm at a time.
- Tilt covers: only 0.6 mm are left above the bayonet groove. Print one ring (PLA+) and one disc (PETG) first and
  try the snap.
- Drums are printed with a vertical axis, so bearing seats and sliding surfaces come out round.
- Column, drums, forks and cradle have internal supports: remove them carefully from servo seats and cable channels.
- PETG: low fan on the first layers, glue stick or release agent on PEI. PLA+: normal fan.
- The camera plate fits the Camera Module 3 (Wide included).

Designed by Massimiliano Sandrin - https://www.emgi.it
