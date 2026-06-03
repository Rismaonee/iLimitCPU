# iLimitCPU

CPU throttler for macOS/Linux — cap any process to a percentage limit using SIGSTOP/SIGCONT cycling.

## Install

```bash
# Clone and link
git clone https://github.com/Rismaonee/iLimitCPU.git
cd iLimitCPU
chmod +x iLimitCPU
ln -s "$(pwd)/iLimitCPU" /usr/local/bin/iLimitCPU   # or ~/.local/bin/iLimitCPU
```

**Requirements:** `bash`, `perl` or `python3`, `fzf` (for interactive mode only).

```bash
brew install fzf   # macOS
```

## Usage

```bash
iLimitCPU                          # interactive picker (fzf)
iLimitCPU Chrome 30                # cap all Chrome processes at 30%
iLimitCPU -d 2h node 50            # cap node at 50% for 2 hours
iLimitCPU -n "Google Chrome" 25    # cap + macOS notification
iLimitCPU --top                    # show top CPU consumers
iLimitCPU --list                   # show active limits
iLimitCPU --watch                  # live monitor active limits
iLimitCPU --stop Chrome            # remove cap from Chrome
iLimitCPU --stop-all               # remove ALL caps
iLimitCPU --save gaming            # save active limits as preset
iLimitCPU --load gaming            # restore preset
```

## How it works

Uses a 100ms SIGSTOP/SIGCONT cycle. At 50% cap: 50ms running, 50ms paused. At 10% cap: 10ms running, 90ms paused. Zero dependencies beyond standard Unix tools.

## License

MIT
