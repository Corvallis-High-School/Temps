# Instructions

## Make a Fork of this repository

1. Append your GitHub username to the new Repository name
   - If your username is StudentCHS, the new repository will be processing-starter-web-StudentCHS
2. Make sure to select Corvallis-High-School as the owner of this repository
   - You should have received an invitation to join Corvallis-High-School
   - This way you do not need to add me as a collaborator
   - You will also be able to take advantage of more Codespaces allocations

## NYC Temperature Heatmap: Starter Guide

Turn a text file of NYC daily high temperatures into a color-coded grid, using objects.
**Pipeline:** read the file → split each line → build an object → draw a square.

## Files

- `Sketch.java`: starter code. The Scanner and the color method are already written.
- `temps.txt`: one day per line, in the format `month day temp`, for example `Jan 24 17`.
Run the sketch first. It prints every line of the file and draws a blue-to-red legend.

## What's already done

- `loadData()` reads the file line by line with `s.nextLine()`.
- `tempColor(int t)` returns a color between blue (`minT`) and red (`maxT`). Use it as the `fill()` for each square.

## Your tasks

**TODO 1: Parse each line** (in `loadData()`)
- Split the line at the spaces: `line.split(" ")`
- `parts[0]` is the month. Keep it as a `String`.
- `parts[1]` is the day. Convert it to an `int` with `Integer.parseInt()`.
- `parts[2]` is the temperature. Convert it to an `int` with `Integer.parseInt()`.

**TODO 2: Build objects**
- Create a `DayRecord` class with `private` instance variables `month`, `day`, `temp`, a constructor, and getters.
- Uncomment `days` in `Sketch`, then add one new `DayRecord(...)` per line.

**TODO 3: Find the range**
- Loop through `days` to find the lowest and highest temperatures.
- Store them in `minT` and `maxT`. They start as placeholder values.

**TODO 4: Draw the heatmap** (in draw())
- Loop through `days`, drawing one square per `DayRecord`.
- Column: `day - 1`. Row: `0` for Jan, `1` for Feb.
- Use `fill(tempColor(...))`, then `rect(...)`.

## Check yourself
- [ ] The console shows every line of the file.
- [ ] `days.size()` prints 53.
- [ ] `minT` is 17 and `maxT` is 54.
- [ ] The coldest day (Jan 24) is the bluest square and the warmest (Jan 9) is the reddest.

## Extensions

- Load a full year of data. 
- Add a row per month
- Make the grid size depend on the data, not hardcoded numbers.