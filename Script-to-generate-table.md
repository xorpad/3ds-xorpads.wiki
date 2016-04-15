```sh
#!/usr/bin/env bash

shopt -s nullglob

# Use RomCenter numbered dats

print_table() {
    entries=()
    missing=()

    while IFS="$(printf '\xac')" read -r _ title _ _ _ _ crc _; do
        [ -n "$crc" ] || continue
        xorpad=$(echo *.${crc,,}.Main.exheader.xorpad)
        read -r number _ title <<< "$title"
        entries+=("$number | $title | $crc | ${xorpad:+"[${xorpad:0:16}](../raw/master/$xorpad)"}")
        if [ -z "$xorpad" ]; then
            missing+=("$number | $title | $crc")
        fi
    done

    if [ "$1" = missing -a ${#missing[@]} -gt 0 ]; then
        echo
        echo "Number | Title | CRC32"
        echo "-------|-------|------"

        printf '%s\n' "${missing[@]}"
    fi

    if [ "$1" != missing ]; then
        echo
        echo "Number | Title | CRC32 | Exheader Xorpad"
        echo "-------|-------|-------|----------------"
        printf '%s\n' "${entries[@]}"
    fi
    echo
}

echo "### Navigate this page:"
echo "1. [Missing Nintendo - Nintendo 3DS](#missing-nintendo---nintendo-3ds)"
echo "1. [Missing Nintendo - Nintendo 3DS (DLC)](#missing-nintendo---nintendo-3ds-dlc)"
echo "1. [Nintendo - Nintendo 3DS](#nintendo---nintendo-3ds)"
echo "1. [Nintendo - Nintendo 3DS (DLC)](#nintendo---nintendo-3ds-dlc)"
echo

echo "## Missing Nintendo - Nintendo 3DS"
print_table missing < "./Nintendo - Nintendo 3DS ("[0-9]*.dat

echo "## Missing Nintendo - Nintendo 3DS (DLC)"
print_table missing < "./Nintendo - Nintendo 3DS (DLC) "*.dat

echo "## Nintendo - Nintendo 3DS"
print_table < "./Nintendo - Nintendo 3DS ("[0-9]*.dat

echo "## Nintendo - Nintendo 3DS (DLC)"
print_table < "./Nintendo - Nintendo 3DS (DLC) "*.dat

```