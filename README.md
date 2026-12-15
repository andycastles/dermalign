# DermAlign

Lines up a later photo ("final") with an earlier one ("original") by dragging
matching landmarks together, then reads off where any spot on one sits on the
other.

Open `index.html` in a current desktop browser. There is no build step, server
or dependency. A content security policy in the page blocks all network
requests, so photos stay in the browser.

## Use

1. Load both photos.
2. Press any point on the overlaid final photo and drag it to its match on the
   original. In side by side, click the final photo, then the original. Two
   fingers, a right-drag or the Pan tool move the view.
3. Surround the area of interest with pins.
4. Hover to read matching coordinates. Choose Probe and click to keep a mark.

## Accuracy

- **Fit px**: error left at a pin after the fit. With a thin-plate spline at
  smoothness 0 this is always about zero, so it says nothing about accuracy.
- **Check px**: how far off a pin would be if it were left out of the fit. This
  is the figure to judge by. A high value usually means a misplaced pin.
- The readout warns when the pointer is outside the pinned area.

## Notes

- Coordinates are pixels from the top left, after EXIF rotation.
- Pins are saved in localStorage per pair of photos (file name and size). The
  photos are not stored, so pick them again to resume.
- The live view uses a copy of at most 4096 px on the long side. PNG export
  uses the full image. Phones use 3072 px live and cap the export at 16 MP.
