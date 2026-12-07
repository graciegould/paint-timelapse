# paint-timelapse

Pictures of the shared painting board at [graciegould.com/paint](https://graciegould.com/paint), kept for its timelapse.

While people paint, the site takes a small picture of the whole board every couple of minutes, only when the painting has changed. About once an hour the new pictures are added to this repository automatically, in one commit.

All times are UTC. Pictures are in `frames/`, a folder per month, and in it one folder per hour of painting:

```
frames/2026-12/2026-12-04_2100-2200/2026-12-04_21-30-00Z_97392.webp
```

Each file is named by the second it was taken and the board's version number then, so the names sort by time. An hour nobody painted has no folder.

Each hour folder also has a `people.json`: for every picture in it, when it was taken, how many people painted since the picture before it, and how many had the board open at that moment (`null` where they were not counted). Only those two numbers are kept, never who anyone was.

Watch the timelapse at [graciegould.com/paint](https://graciegould.com/paint).
