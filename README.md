# clickflash

A black window that flashes white for one frame on every click or key press, for measuring click-to-photon
latency.

    clickflash --fullscreen
    clickflash --log flashes.jsonl     # every click and flash, with timestamps

`clickflash --help` for the rest. Q or Escape quits.

With `--no-vsync`, one frame is too short for a camera or compositor to catch. Add `--flash-ms 34` to keep each
flash up longer.

Clicks that arrive during a flash don't get their own. They're counted as merged.

## Prereqs

- Vulkan 1.3

## Installing

On Linux, grab the release tarball, check it against its checksum, and put the binary in `~/.local/bin`:

    name=clickflash-linux-$(uname -m)
    curl -fLO https://github.com/porkloin/clickflash/releases/latest/download/$name.tar.gz
    curl -fLO https://github.com/porkloin/clickflash/releases/latest/download/SHA256SUMS
    sha256sum -c --ignore-missing SHA256SUMS
    tar xzf $name.tar.gz
    install -Dm755 $name/clickflash ~/.local/bin/clickflash

Or with Homebrew:

    brew install porkloin/tap/clickflash

Note: on older Linux distros where Homebrew uses its own glibc, it may not be able to load your GPU
driver. In that case, use a binary from the [releases page](https://github.com/porkloin/clickflash/releases) instead.

## Log

`--log` writes a line of JSON for each click and each flash:

    {"event":"input","input":1,"kind":"click","click_id":1,"t_us":123456789,"unix_us":1793728374923981}
    {"event":"flash","flash":1,"input":1,"click_id":1,"t_us":123456870,"unix_us":1793728374924062,"input_to_submit_us":81}

- `t_us` is `CLOCK_MONOTONIC_RAW` in microseconds, and `unix_us` is the same moment in wall clock time.
- A flash is timed when its first white frame is submitted to the GPU, so time spent waiting for vsync isn't
  included.
- `click_id` comes from where the pointer is, as a cell in a 64x32 grid over the window.
  [gamestream-test-client](https://github.com/porkloin/gamestream-test-client) uses it to match its clicks to the log.

## Building

    cargo build --release

GPL-3.0
