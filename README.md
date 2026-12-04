# Image Filters

A C++ command-line image editor that applies 16 filters to an image and saves the result.

## Features

- Load an image, apply filters one after another, then save (e.g. as `.png` or `.jpg`) or load a new image
- 16 filters:
  1. Grayscale
  2. Black and white
  3. Invert
  4. Frame
  5. Flip (horizontal or vertical)
  6. Rotate (90, 180, 270 degrees)
  7. Darken / lighten by a percentage
  8. Resize
  9. Merge two images (common area, or resize both to the larger size)
  10. Detect edges
  11. Crop
  12. Blur (adjustable level)
  13. Sunlight
  14. TV lines
  15. Purple
  16. Infrared

## How to run

This program needs `Image_Class.h`, the image library provided by the course (Faculty of Computers and AI, Cairo University). It is **not included** in this repository. Put `Image_Class.h` and the files it depends on next to `main.cpp`, then:

```bash
g++ -std=c++17 -o image-filters main.cpp
./image-filters
```

## Credits

Team project (4 students) for the Object-Oriented Programming course at the Faculty of Computers and AI, Cairo University.

My part:

- Filter 3: Invert
- Filter 7: Darken / Lighten
- Filter 11: Crop
- Filter 15: Purple
