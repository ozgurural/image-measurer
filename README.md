<p align="center">
  <img src="docs/floor-plan.webp" width="88%" alt="A floor plan open in Image Measurer. The front door is the reference line, and three green lines show the size of the rooms in metres.">
</p>

# Image Measurer

**Measure real distances on any picture.**

Draw a line along something whose size you know and type that size. From then on, every line you draw is measured in the same unit. In the plan above, the front door is 0.9 m wide, so the living room turns out to be 3.92 m.

It suits floor plans, maps, technical drawings, microscope images, and photos taken straight on.

## Quick start

With Python 3.8 or newer:

```bash
git clone https://github.com/ozgurural/image-measurer.git
cd image-measurer
pip install PyQt5 numpy
python image_measurer.py
```

No picture at hand? Try the plan above: [`docs/plan.png`](docs/plan.png).

## How to measure

1. **Open** an image with `Ctrl+O` (`Cmd+O` on a Mac).
2. **Set the scale.** Click the two ends of something you know, such as a door or a scale bar, and type its length.
3. **Measure.** Click the two ends of anything else. Its length appears next to the second point, in the unit you typed.
4. **Save** the picture with your lines on it with `Ctrl+S`.

| To | Do this |
| --- | --- |
| Zoom | Turn the mouse wheel |
| Move the picture | Drag it with the right mouse button |
| Change the scale | Open the image again |

## Good to know

Everything you measure has to lie as far from the camera as the reference does. On a photo taken at an angle, lengths come out wrong.

Found a problem, or missing something? [Open an issue](https://github.com/ozgurural/image-measurer/issues).

## License

[MIT](LICENSE)
