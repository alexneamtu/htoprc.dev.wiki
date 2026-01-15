# htoprc Format

The htoprc file configures htop's appearance and behavior.

## File Location

- Linux: `~/.config/htop/htoprc`
- macOS: `~/.config/htop/htoprc`

## Basic Structure

```ini
# htoprc - htop configuration file
htop_version=3.3.0
config_reader_min_version=3

# Display settings
color_scheme=0
tree_view=0
header_margin=1

# Header meters (left/right columns)
header_layout=two_50_50
column_meters_0=LeftCPUs Memory Swap
column_meter_modes_0=1 1 1
column_meters_1=RightCPUs Tasks LoadAverage Uptime
column_meter_modes_1=1 2 2 2

# Process columns
fields=0 48 17 18 38 39 40 2 46 47 49 1
sort_key=46
sort_direction=1
```

## Key Settings

### Color Schemes

| Value | Name |
|-------|------|
| 0 | Default |
| 1 | Monochromatic |
| 2 | Black on White |
| 3 | Light Terminal |
| 4 | MC |
| 5 | Black Night |
| 6 | Broken Gray |

### Header Layout

| Value | Description |
|-------|-------------|
| `two_50_50` | Two columns, 50/50 split |
| `two_33_67` | Two columns, 33/67 split |
| `two_67_33` | Two columns, 67/33 split |
| `three_33_34_33` | Three columns |
| `four_25_25_25_25` | Four columns |

### Meter Types

| ID | Name |
|----|------|
| 0 | LeftCPUs |
| 1 | RightCPUs |
| 2 | Memory |
| 3 | Swap |
| 4 | Tasks |
| 5 | LoadAverage |
| 6 | Uptime |
| 7 | Battery |
| 8 | Hostname |
| 9 | Clock |
| ... | [See full list](https://github.com/htop-dev/htop/blob/main/Meter.h) |

### Meter Modes

| Value | Display |
|-------|---------|
| 1 | Bar |
| 2 | Text |
| 3 | Graph |
| 4 | LED |

### Process Columns

| ID | Column |
|----|--------|
| 0 | PID |
| 1 | Command |
| 2 | STATE |
| 17 | PERCENT_CPU |
| 18 | PERCENT_MEM |
| 38 | USER |
| 39 | NICE |
| 46 | PERCENT_CPU |
| 47 | PERCENT_MEM |
| 48 | USER |
| 49 | TIME |

## Boolean Settings

```ini
tree_view=1               # Show process tree
hide_kernel_threads=1     # Hide kernel threads
hide_userland_threads=1   # Hide userland threads
shadow_other_users=1      # Dim other users' processes
show_thread_names=1       # Show thread names
highlight_base_name=1     # Highlight command name
highlight_megabytes=1     # Color large memory values
enable_mouse=1            # Enable mouse support
```

## References

- [htop source code](https://github.com/htop-dev/htop)
- [htop man page](https://man7.org/linux/man-pages/man1/htop.1.html)
