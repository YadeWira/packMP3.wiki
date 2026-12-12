# Troubleshooting

Messages you may see, what they mean and what to do.

| Message | Meaning | What to do |
|---|---|---|
| `truncated or corrupt pm3 stream (...)` | the `.pm3` is damaged or cut short; the part in brackets says which field | restore the archive from a backup; packMP3 cannot repair it. If it was just made from a damaged MP3, compress again with `-ver` |
| `corrupt pm3 header (frame count)` | the header declares more frames than the decoder accepts. Archives from before v3.0g of very long silent files can show it | decompress with the same build that made it is not enough: re-compress the original with v3.0g, which refuses such files up front |
| `N frames in M bytes would not decode, keeping the file as is` | a very long, almost silent file (over 2^20 frames) cannot be stored in a form the decoder accepts | none needed: the MP3 is untouched |
| `no size gain -- stored as-is` | compression did not help (tiny files, or files the backend cannot take); the file is kept verbatim and still decodes to the original | none |
| `error: N bytes of non-audio data between frames ... cannot be stored losslessly` | an MP1/MP2 file with junk between frames; it is stored as is | none |
| `ERROR: unknown switch: -x` | a misspelled switch (exit 2). The output folder is glued: `-odout/`, not `-od out/` | check `packMP3 -h` |
| `file from a newer packMP3 build; upgrade to decode` | the archive was written by a newer release | update packMP3 |
| `incompatible file, use packMP3 vX.Y` | the archive is from another main version (for example v1.x) | use the version named |
| `warning (skipped file)` | the MP3 is not strictly compliant, so packMP3 skipped it to stay bit-exact | `-p` compresses it anyway, but the result may not be byte-equal |
| Windows: missing privileges when dragging many files | a Windows limit | use the command line |

Exit codes: 0 ok, 1 at least one file failed, 2 usage error. For anything else, see
[Reporting bugs](Reporting-bugs).
