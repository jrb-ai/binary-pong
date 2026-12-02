# binary-pong

Pong for macOS on Apple Silicon, written as raw machine code. No compiler, assembler or linker was used. The program is **1,594 bytes**, and each one is written out in `pong.bits` as 8 binary digits with a comment.

Unlike [binary-snake](https://github.com/jrb-ai/binary-snake), there was no hex stage. Every byte was typed directly as binary digits.

## Byte count

| Part | Bytes |
|---|---:|
| Mach-O header and 9 load commands | 568 |
| ARM64 code (227 instructions) | 908 |
| Data: 9 emoji glyphs, terminal escape codes, the two end lines and 7 padding bytes | 110 |
| Empty string table in `__LINKEDIT` | 8 |
| **Total written by hand** | **1,594** |

The file on disk is larger. The `@` line in `pong.bits` pads with zero bytes so that `__LINKEDIT` starts on the next 16 KiB page, which gives 16,392 bytes. Then `codesign` adds an ad-hoc signature of 344 bytes, so `pong` is 16,736 bytes. macOS on Apple Silicon does not run an unsigned executable.

## The game

You are the monkeys 🐵 on the left. The CPU is the robots 🤖 on the right. The ball is a bug 🐞. The scores are in binary, and the first to 111 wins. The emoji are UTF-8 bytes, also written by hand as binary digits.

The ball moves across one character at a time. It moves up and down a whole row at a time, because a terminal can put an emoji only on a whole row.

## How it was made

Claude, an AI model by Anthropic, wrote the bytes from prompts by JRB AI. It typed every binary digit itself. It did not call an assembler, and no script produced or converted any digits. Tools only read and checked the work.

Three Claude Opus 5.5 agents each wrote a complete first version. All three had 0 wrong instruction words at their first build, and the smallest was kept. Claude Fable 5.2 then slowed the game down and added the emoji and the smoother ball, also by hand in binary digits. Each of those builds also had 0 wrong instruction words at the first build.

Two checks ran on each build. The first compared the comment on every instruction with the disassembler `otool -tv`. The second ran the real program in a terminal and compared every tick with a Python model of the game. These checks are development tools and are not in this repository.

`build.py` is a bit loader, not an assembler. It knows no instructions or labels. It turns each group of 8 binary digits into one byte, applies the `@` padding (its offset is in binary digits too) and signs the file.

## Run

Needs macOS on Apple Silicon.

```
python3 build.py
./pong
```

Move with w and s or the up and down arrow keys. Press q to quit.

The build is deterministic: `build.py` gives the same 16,736 bytes each time.

## Licence

Apache-2.0. See `LICENSE`.
