# Known issues

| Issue | Workaround |
|---|---|
| Camera magnet glitch creates pig IDs above 19 | Handled automatically by `posture/id_corrections.py`. Unknown cases are set aside and listed in `data_quality.csv`. |
| A skipped stall shifts later pig IDs by one | Listed as `missing_stalls` in `data_quality.csv`. Needs a manual image check. |
| Camera downtime Feb 16–17 and Feb 20–22 | No frames exist for those dates. The pipeline handles the gap. |
| Pigs 18 and 19 are empty stalls in the 2026 round | The pig-presence detector filters them out. |
| Legacy `_cropped.jpg` files | Detected and not cropped twice. |
| `models/` and `outputs/` are not in Git | Download models from the release. Outputs are generated locally. |
| Not enough disk space for raw data on a laptop | Run training and full inference on the lab PC. |
| Colab can't see "Shared with me" folders | Add a shortcut to My Drive first. |

## Clean data window

Of 3,766 timestamp folders audited, 97.6% have exactly 20 pigs. The cleanest period is **Feb 23 – Mar 12** (17 days with clear posture cycles).
