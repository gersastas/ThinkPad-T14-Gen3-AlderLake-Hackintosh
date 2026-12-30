# Known issues / troubleshooting

| Issue | Status / next check |
|---|---|
| 3 zero-scored Geekbench Metal workloads | Record exact versions and results; compare with upstream issues; do not treat total 684 as a valid score. |
| Green stripes on initial login | Previously observed; retest after the latest graphics changes. |
| eDP cold boot | Initially no acceleration; latest owner-reported cold boot works. Repeat and record. |
| Internal microphone | Not working; wired headset mic is a workaround. |
| CPU temperature sensors | SMC tools failed to read temperatures. |
| CPU topology | 4 physical/16 logical reported; 12 physical cores in hardware. |
| USB port map | UTBDefault is enabled, no dedicated machine-specific UTBMap was found in the EFI. Verify all ports and prepare a map separately. |
| OpenCanopy LoadEarly=true | Original snapshot differs from upstream ocvalidate recommendation. Test false on separate media. |
| Sonoma/Sequoia/Golden Gate | Not verified on this exact configuration; the Tahoe-specific Wi-Fi and audio entries are kernel-limited. |

Restore the saved working EFI if a test fails. Collect diagnostic logs before changing multiple variables. Reject unexpected config errors; use matching OpenCore tooling.
