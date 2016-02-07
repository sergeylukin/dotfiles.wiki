## Shortcuts

- `Cmd + 0` - hide/show navigation panel (left)
- `Fn + Cmd + 0` - hide/show attributes panel (right)
- `Cmd + Enter` - switch to Standard editor. Useful when switching from Assistance editor
- `Fn + Cmd + Up/Down` - switch between `*.h` / `*.m` related files

## Simulator

Change simulator scale with following shortcuts:

- 100% scale use `CTRL+1` or `CMD+1`
- 75% scale use `CTRL+2` or `CMD+2`
- 50% scale use `CTRL+3` or `CMD+3`
- 33% scale use `CTRL+4` or `CMD+4`
- 25% scale use `CTRL+5` or `CMD+5`

## Objective-C stuff I wouldn't remember

### Methods call

Square brackets send messages (call methods?). In square brackets there may be 2 entities separated by a space. Basically, the left one is a `to`, the right one is `the message`. So `[Calculator alloc]` basically sends message `alloc` to class `Calculator` (make sure you have it imported with `#import "Calculator.h"` or similar). As far as I'm concerned this may be replaced with `Calculator.alloc` which looks so much more appealing to me but am not sure if that's correct format atm, will update this message when I get more on this.

### Initialization

Say we have class `Calculator` and we want to instantiate it. We'd write this crypt: `[[Calculator alloc] init]`
Why alloc and why init? That's how it is, `alloc` is the first thing to do, which allocates memory, and `init` is the second thing to do, which sets up Class Instance I guess. What am I doing here, I miss sane programming languages so much.